# Experiment pipelines

This page summarizes the main experiment pipeline patterns currently used in NeuroAE. The examples are based on archived experiment configurations, but they are intentionally reduced to the main attributes instead of reproducing the full files.

All experiment configs follow the same top-level structure:

```yaml
default:
  data: ...
  model: ...
  training: ...

experiment_name:
  static_params: ...
  exp_params: ...
```

General rules:

- `default` defines the shared baseline for all experiment sets.
- `static_params` fixes values for one family of runs.
- `exp_params` defines the values that should be swept.
- The experiment runner builds the Cartesian product of all lists inside `exp_params`.

## 1. Simple hyperparameter search

Example reference: `archive/exp_run7.0/experiments.yml`

Use this pattern when the dataset and evaluation setup stay fixed and the goal is to search model and training hyperparameters.

Main configuration attributes:

- `default.data.data`
  - fixed dataset choice such as `type`, `parcelations`, `cache_file`, `cache_mode`
  - fixed preprocessing such as `normalize`, `transpose`, `fc_input`, `flatten`
- `default.training`
  - shared optimizer and training settings such as `num_epochs`, `learning_rate`, `weight_decay`
  - shared loss settings in `loss_params`
  - shared evaluation scope, usually `combined`
- per model family in `static_params.model`
  - fixed `name`
- per model family in `exp_params`
  - architecture parameters such as `latent_dim`, `hidden_dims`, `kernel_size`
  - repeated seeds under `training.reproducibility.seed`
  - optional loss parameters such as `training.loss_params.beta`

Typical use:

- Compare multiple architectures under the same data representation.
- Sweep latent size, hidden widths, kernel size, or VAE beta.
- Repeat each setting over several random seeds.

Minimal shape:

```yaml
default:
  data:
    data:
      type: ADNI2
      parcelations: 400
      cache_mode: load
      cache_file: data/...
  training:
    evaluation_scope: combined
    num_epochs: 1000

VAE:
  static_params:
    model:
      name: VAE
  exp_params:
    model:
      latent_dim: [32, 16, 8]
      hidden_dims: [[32, 16], [32]]
    training:
      loss_params:
        beta: [1.0, 0.5, 0.0]
      reproducibility:
        seed: [42, 100, 1007]
```

## 2. Parcellation comparison

Example reference: `archive/exp_run7.2/experiments.yml`

Use this pattern when the main question is whether model performance changes across different brain parcellation granularities.

Main configuration attributes:

- shared defaults in `default`
  - common preprocessing and training settings
- per experiment set in `static_params.data.data`
  - `parcelations`
  - matching `cache_file`
- per experiment set in `static_params.model`
  - one fixed model architecture per set
- per experiment set in `exp_params.training.reproducibility.seed`
  - repeated seeds for robustness

What changes relative to a simple hyperparameter search:

- the primary comparison axis is the input representation, not the model hyperparameters
- each experiment set usually fixes the best-known model settings and only varies the seed

Minimal shape:

```yaml
LAE_400:
  static_params:
    data:
      data:
        parcelations: 400
        cache_file: data/ADNI_preprocessed_cache_400.pt
    model:
      name: LAE
      latent_dim: 32
  exp_params:
    training:
      reproducibility:
        seed: [42, 100, 1007]

LAE_100:
  static_params:
    data:
      data:
        parcelations: 100
        cache_file: data/ADNI_preprocessed_cache_100.pt
    model:
      name: LAE
      latent_dim: 32
  exp_params:
    training:
      reproducibility:
        seed: [42, 100, 1007]
```

Typical use:

- Compare `100` vs `400` parcels with the same architecture.
- Check whether the best model at one parcellation stays competitive at another.
- Isolate representation effects from optimization noise by keeping only seed variation.

## 3. Per-group evaluation

Example reference: `archive/exp_run7.3/experiments.yml`

Use this pattern when the model is still trained on the combined dataset, but evaluation should report separate metrics for each clinical group.

Main configuration attributes:

- `default.training.evaluation_scope: per_group`
- otherwise the structure is similar to the standard hyperparameter or model comparison setup
- experiment sets usually fix the model architecture and vary only the seed

Important behavior:

- training still uses the combined data unless `data.groups` is changed
- only evaluation is changed to report per-group metrics
- this is useful to see whether a model performs differently on `HC`, `MCI`, and `AD`

Minimal shape:

```yaml
default:
  training:
    evaluation_scope: per_group

ConvVAE:
  static_params:
    model:
      name: ConvVAE
      latent_dim: 32
      hidden_dims: [32, 16]
      kernel_size: 5
    training:
      loss_params:
        beta: 0.5
  exp_params:
    training:
      reproducibility:
        seed: [42, 100, 1007]
```

Typical use:

- Detect whether the reconstruction or latent-space quality is uneven across groups.
- Check whether a model that looks good in aggregate is weak on one clinical subgroup.

## 4. Shared encoder with group-specific decoders

Example reference: `archive/exp_run7.4/experiments.yml`

This is the most structured pipeline. It is used to train one general model first, then fine-tune separate group-specific decoders while keeping the encoder fixed.

Main configuration attributes:

- `default.training.pipeline: group_transfer_matrix`
- `default.training.evaluation_scope: combined`
- supported base models only:
  - `LAE`
  - `VAE`
  - `ConvAE`
  - `ConvVAE`
  - `MonaiAEKL`
- model must support:
  - `freeze_encoder()`
  - `reset_decoder()`

Minimal shape:

```yaml
default:
  model:
    name: LAE
  training:
    pipeline: group_transfer_matrix
    evaluation_scope: combined

LAE:
  static_params:
    model:
      name: LAE
      latent_dim: 32
  exp_params:
    training:
      reproducibility:
        seed: [42, 100, 1007]
```

### How this pipeline works

The pipeline is not just a different reporting mode. It changes the training procedure itself.

Step 1. Train a general model

- The model is trained once on the full configured dataset.
- This produces a general encoder and decoder.
- The resulting experiment is tracked as the `general` stage.

Step 2. Evaluate the general model per group

- After general training, evaluation is run with per-group reporting internally.
- This establishes the baseline performance of the shared model on each clinical group.

Step 3. Build one fine-tuning run per clinical group

- The pipeline resolves the training groups from `data.groups` or from the discovered dataset labels.
- For each group, it creates filtered loaders that keep only that group's training and validation samples.
- The test split remains available for evaluation.

Step 4. Reuse the general weights

- A fresh model instance is created for the target group.
- The weights from the general model are loaded into it.
- The encoder is frozen.
- The decoder is reset to a fresh state.

Step 5. Fine-tune group-specific decoders

- Each group-specific run trains only the decoder side against that group's data.
- This produces one child experiment per group.

Step 6. Evaluate each fine-tuned model

- Each child model is evaluated with per-group reporting.
- The pipeline records which child experiment belongs to which group.

### Why use this pipeline

This setup is useful when the hypothesis is:

- the latent representation should capture information shared across all clinical groups
- the reconstruction mapping may need to specialize by group

In practice, it separates two roles:

- shared encoder: learns a common representation
- group-specific decoder: adapts reconstruction to `HC`, `MCI`, or `AD`

### Key configuration choices

`training.pipeline`

- must be `group_transfer_matrix`
- this pipeline is only supported in experiment mode

`data.groups`

- optional but important
- if set, it explicitly defines which clinical groups participate
- if omitted, the pipeline uses the groups discovered in the dataset

`training.reproducibility.seed`

- usually swept in `exp_params`
- each seed generates a full transfer pipeline: one general run plus one fine-tuned run per group

`model`

- should usually stay fixed within one experiment family
- this pipeline is more expensive than a simple search, so it is common to compare a few selected models rather than many architecture variants at once

### Recommended usage pattern

A practical way to use this pipeline is:

1. Run a standard hyperparameter search first.
2. Select one or a few strong model configurations.
3. Re-run them with `pipeline: group_transfer_matrix`.
4. Compare the general model against the group-specific decoder variants.

### When not to use it

Avoid this pipeline when:

- you only need per-group metrics
  - use `evaluation_scope: per_group` instead
- you are still broadly tuning architecture hyperparameters
  - use a standard search first
- the model does not implement encoder freezing and decoder reset

## Choosing the right pipeline

Use:

- simple hyperparameter search when the main question is model selection
- parcellation comparison when the main question is input representation
- per-group evaluation when the main question is fairness or robustness across clinical groups
- shared encoder with group-specific decoders when the main question is whether common latent structure plus group-specific reconstruction improves results
