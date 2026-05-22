# Configuration setup

NeuroAE reads configuration from YAML files under `config/` by default:

- `config/data.yml`
- `config/model.yml`
- `config/training.yml`
- `config/experiments.yml`

These defaults come from `src/neuroae/__main__.py` and are also overridable from the CLI with:

- `--data-config`
- `--model-config`
- `--training-config`
- `--experiment-config`

## CLI defaults

Relevant runtime defaults:

- `--mode train`
- `--data-dir ./data`
- `--device mps`
- `--num-workers 0`
- `--results-dir-name results`
- `--delete-model-after-eval true`
- `--dry-run false`

## Data config

Default file: `config/data.yml`

```yaml
data:
  type: ADNI2
  batch_size: 32
  parcelations: 400
  cache_file: data/ADNI_preprocessed_cache_400.pt
  cache_mode: load
  fc_input: false
  flatten: false
  normalize: true
  pad_features: false
  preserve_timepoints: false
  random_seed: 42
  timepoints_as_samples: false
  transpose: true
  truncate_features: false
filter:
  apply_demean: true
  apply_detrend: true
  apply_finalDetrend: false
  fhi: 0.08
  flp: 0.008
  k: 2
  remove_artifacts: true
  tr: 3000
  type: BandPassFilter
```

### `data` section

| Key | Type | Default if missing | Notes |
|---|---|---|---|
| `type` | str | `ADNI` | Supported by the loader entrypoint: `ADNI`, `ADNI2`, `ADNI3`, `HCP`, `EBRAINS`. |
| `batch_size` | int | `16` | Batch size used for train/val/test dataloaders. |
| `random_seed` | int | `42` | Used for dataset splitting and as fallback reproducibility seed. |
| `train_split` | float | `0.7` | Used when val/test groups are not explicitly separated in the prepared dataset. |
| `val_split` | float | `0.15` | Test split is the remainder. |
| `groups` | list[str] | dataset-dependent | If omitted, all discovered dataset groups are used. |
| `transpose` | bool | `false` | Transposes each subject timeseries before later processing. |
| `flatten` | bool | `false` | Flattens each sample after preprocessing. |
| `pad_features` | bool | `false` | Pads the last feature dimension to a multiple of 4. |
| `truncate_features` | bool | `false` | Truncates the last feature dimension to a multiple of 4. |
| `timepoints_as_samples` | bool | `false` | Reshapes one subject `(T, R)` into `T` samples of size `R`. |
| `fc_input` | bool | `false` | Converts timeseries into FC matrices before model input. |
| `preserve_timepoints` | bool | `false` | Passed through loader metadata and batching utilities. |
| `normalize` | bool | `false` | Fits `StandardScaler` on train split, reuses it for val/test. |
| `cache_mode` | str | `none` | One of `none`, `load`, `create`. |
| `cache_file` | str | `null` | Required when `cache_mode` is `load` or `create`. |
| `use_bio_levels` | list[str] | `[]` | Enables biomarker prediction heads and biomarker preprocessing. |
| `parcelations` | int | dataset-dependent | Parcellation size. Used by `ADNI2`, `ADNI3`, `HCP`, `EBRAINS`. |
| `parcellation_type` | str | `Schaefer` | Used by `ADNI3`. Supported values: `Schaefer`, `Glasser`. |
| `parcelation_type` | str | alias | Backward-compatible alias for `parcellation_type`. |
| `merge_groups` | bool | `true` | Used by `ADNI3` to merge source labels into `HC`, `MCI`, `AD`. |
| `tr` | float | `2.25` | Used only by `EBRAINS` loader. Units are seconds there. |

Constraints enforced by dataset code:

- `pad_features` and `truncate_features` cannot both be `true`.
- `timepoints_as_samples` and `flatten` cannot both be `true`.
- `fc_input` cannot be combined with `timepoints_as_samples`.

Notes:

- `cache_mode=load` loads a previously saved preprocessed cache and skips raw dataset loading.
- `cache_mode=create` saves the prepared train/val/test datasets into `cache_file`.
- `parcellation_type` defaults to `Schaefer`; helper code also still accepts the older misspelled `parcelation_type`.
- For `ADNI3`, the effective default parcellation size is `400` for `Schaefer` and `360` for `Glasser`.

### `filter` section

Filtering is applied only when `filter.type: BandPassFilter`.

| Key | Type | Required with `BandPassFilter` | Notes |
|---|---|---|---|
| `type` | str | yes | Must be `BandPassFilter`. |
| `tr` | float | effectively yes for cache load | TR in milliseconds for filter construction. During raw loading, dataset TR is used instead. |
| `flp` | float | yes | Low cutoff frequency. |
| `fhi` | float | yes | High cutoff frequency. |
| `k` | int | yes | Filter order parameter. |
| `remove_artifacts` | bool | yes | Passed directly to `BandPassFilter`. |
| `apply_demean` | bool | yes | Passed directly to `BandPassFilter`. |
| `apply_detrend` | bool | yes | Passed directly to `BandPassFilter`. |
| `apply_finalDetrend` | bool | yes | Passed directly to `BandPassFilter`. |

## Model config

Default file: `config/model.yml`

Current example:

```yaml
model:
  latent_dim: 32
  name: LAE
```

### Common `model` keys

| Key | Type | Required | Notes |
|---|---|---|---|
| `name` | str | yes | Supported values are listed below. |
| `latent_dim` | int | yes | Required by all currently supported models. |
| `load_path` | str | no | If set, loads pretrained weights before training. |
| `freeze_encoder` | bool | no | Used only when `load_path` is set and the model implements `freeze_encoder()`. |
| `reset_decoder` | bool | no | Used only when `load_path` is set and the model implements `reset_decoder()`. |

Supported model names:

- `LAE`
- `LAEPredHeads`
- `VAE`
- `VAEPredHeads`
- `ConvAE`
- `ConvAEPredHeads`
- `ConvVAE`
- `ConvVAEPredHeads`
- `MonaiAEKL`

### Linear and variational models

#### `LAE`

| Key | Type | Required |
|---|---|---|
| `latent_dim` | int | yes |

#### `LAEPredHeads`

| Key | Type | Required / Default |
|---|---|---|
| `latent_dim` | int | required |
| `pred_head_type` | str | default `avg` in config loader, model class default is `gated_temp_pool` |

#### `VAE`

| Key | Type | Required |
|---|---|---|
| `latent_dim` | int | yes |
| `hidden_dims` | list[int] or int | yes |

#### `VAEPredHeads`

| Key | Type | Required / Default |
|---|---|---|
| `latent_dim` | int | required |
| `hidden_dims` | list[int] or int | required |
| `pred_head_type` | str | default `avg` |

Accepted prediction head types for all `*PredHeads` models:

- `avg`
- `conv`
- `conv_no_hidden`
- `temp_pool`
- `gated_temp_pool`

`pred_head_num` is not configured directly; it is inferred from `len(data.use_bio_levels)`.

### Convolutional models

#### `ConvAE`

| Key | Type | Required / Default |
|---|---|---|
| `latent_dim` | int | required |
| `hidden_dims` | list[int] or int | required |
| `kernel_size` | int | default `3`; must be a positive odd integer |

#### `ConvAEPredHeads`

Same keys as `ConvAE`, plus:

| Key | Type | Default |
|---|---|---|
| `pred_head_type` | str | `avg` |

#### `ConvVAE`

Same keys as `ConvAE`.

#### `ConvVAEPredHeads`

Same keys as `ConvAEPredHeads`.

### `MonaiAEKL`

| Key | Type | Required / Default |
|---|---|---|
| `latent_dim` | int | required |
| `hidden_dims` | list[int] or int | required |
| `kernel_size` | int | default `3`; only `3` is accepted |
| `num_res_blocks` | int or list[int] | default `1` |
| `attention_levels` | list[bool] | default all `false`, same length as `hidden_dims` |
| `latent_channels` | int | default `3` |
| `norm_num_groups` | int | optional; auto-resolved if omitted |
| `use_checkpoint` | bool | default `false` |
| `use_convtranspose` | bool | default `false` |
| `with_encoder_nonlocal_attn` | bool | default `true` |
| `with_decoder_nonlocal_attn` | bool | default `true` |
| `include_fc` | bool | default `true` |
| `use_combined_linear` | bool | default `false` |
| `use_flash_attention` | bool | default `false` |

Constraints:

- `attention_levels` length must match `hidden_dims`.
- `num_res_blocks` must be either one integer or one value per hidden layer.
- If `norm_num_groups` is set, every hidden channel count must be divisible by it.

## Training config

Default file: `config/training.yml`

Current example:

```yaml
training:
  checkpoint_selection_metric: swfcd_logreg_joint
  convergence_min_delta: 0.0001
  convergence_patience: 10
  convergence_warmup_epochs: 10
  evaluation_scope: combined
  learning_rate: 0.001
  pipeline: standard
  loss_params:
    loss_per_feature: true
    pred_heads_delta: 0
    swfcd_beta: 0
    swfcd_step: 3
    swfcd_window: 30
  num_epochs: 1000
  reproducibility:
    benchmark: false
    deterministic: true
    enabled: true
    seed: 1007
    warn_only: false
  save_dir: ./models
  vectorize_val_reference: false
  weight_decay: 0.0001
```

### Common `training` keys

| Key | Type | Default if missing | Notes |
|---|---|---|---|
| `num_epochs` | int | `50` | `1` is forced during CLI `--dry-run`. |
| `learning_rate` | float | `1e-3` | Used by `AdamW`. |
| `weight_decay` | float | `1e-4` | Used by `AdamW`. |
| `save_dir` | str | none | Required for normal training/evaluation flow. |
| `loss_params` | dict | implementation-specific | Passed to `model.set_loss_fn_params(...)`. |
| `noise` | dict | `null` | Optional training noise injection. |
| `convergence_patience` | int | `null` | Enables early stopping when set. |
| `convergence_min_delta` | float | `0.0` | Improvement threshold for checkpoint selection / early stop logic. |
| `convergence_warmup_epochs` | int | `0` | Early stopping starts only after this many epochs. |
| `checkpoint_selection_metric` | str | `val_loss` | `swfcd_logreg_joint` and `val_loss` are currently supported by the selector. |
| `vectorize_val_reference` | bool | `false` | Changes how validation SwFCD is computed. |
| `evaluation_scope` | str | `combined` | One of `combined` or `per_group`. |
| `pipeline` | str | `standard` | One of `standard` or `group_transfer_matrix`. Non-standard pipelines are only allowed in `--mode exp`. |
| `batch_size` | int | train loader batch size | Used only inside `group_transfer_matrix` fine-tuning loaders. |
| `num_workers` | int | train loader worker count | Used only inside `group_transfer_matrix` fine-tuning loaders. |
| `dry_run` | bool | `false` | Usually injected by CLI or pipeline code rather than stored permanently. |

### `training.reproducibility`

| Key | Type | Default if missing |
|---|---|---|
| `enabled` | bool | `true` |
| `seed` | int | `data.random_seed` |
| `deterministic` | bool | `true` |
| `warn_only` | bool | `false` |
| `benchmark` | bool | `false` |

These settings control random seeds, deterministic PyTorch execution, CUDNN behavior, and `PYTHONHASHSEED`.

### `training.noise`

Optional noise injection during training:

```yaml
training:
  noise:
    type: gaussian
    std: 0.1
```

or

```yaml
training:
  noise:
    type: mask
    ratio: 0.2
```

Supported values:

- `type: gaussian` with `std`
- `type: mask` with `ratio`

### `training.loss_params`

`loss_params` is expected to be a mapping in the current codebase, not a list of one-key dictionaries.

Commonly used keys:

| Key | Type | Used by |
|---|---|---|
| `loss_per_feature` | bool | `VAE`, `VAEPredHeads`, `ConvAE`, `ConvAEPredHeads`, `ConvVAE`, `ConvVAEPredHeads`, `MonaiAEKL` |
| `beta` | float | variational models |
| `pred_heads_delta` | float | all `*PredHeads` models |
| `swfcd_beta` | float | models with SwFCD auxiliary loss enabled |
| `swfcd_window` | int | training-time SwFCD setup |
| `swfcd_step` | int | training-time SwFCD setup |

## Experiment config

Default file: `config/experiments.yml`

Experiment mode expects:

- `default.data`
- `default.model`
- `default.training`
- one or more named experiment sets

Each experiment set can define:

- `static_params`
- `exp_params`

`static_params` deep-merges fixed overrides into the defaults.

`exp_params` provides lists of candidate values; the experiment runner builds the Cartesian product. Example shape:

```yaml
default:
  data: {}
  model: {}
  training: {}

my_sweep:
  static_params:
    data:
      type: ADNI2
    training:
      pipeline: standard
  exp_params:
    model:
      latent_dim: [16, 32, 64]
      hidden_dims:
        - [64, 32]
        - [128, 64]
```

Notes:

- Duplicate experiment signatures are skipped.
- Already completed experiments are skipped based on tracked metadata.
- `training.pipeline=group_transfer_matrix` is supported only in `--mode exp`.
- `group_transfer_matrix` currently supports only `LAE`, `VAE`, `ConvAE`, `ConvVAE`, and `MonaiAEKL`.
- `*PredHeads` models are explicitly rejected for `group_transfer_matrix`.
