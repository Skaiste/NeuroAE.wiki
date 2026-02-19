The configuration files are `.yaml` files

## Data

Default location `config/data.yaml`

### Data section

| Key | Type | Default if missing | Notes |
|---|---|---|---|
| `batch_size` | int | `16` | Batch size for train/val/test DataLoaders. |
| `train_split` | float | `0.7` | Train ratio for random split. |
| `val_split` | float | `0.15` | Validation ratio for random split. Test is remainder. |
| `datasplit_mode` | str | `none` | Manages the dataset splitting configuration. One of: `none`, `create`, `load` |
| `datasplit_file` | str | `none` | Path to dataset splitting configuration. Must be set when `datasplit_mode is either `create` or `load`. |
| `random_seed` | int | `42` | Seed used for random split permutation. |
| `groups` | list[str] | `["HC", "MCI", "AD"]` | Clinical groups used. |
| `normalize` | bool | `false` | Applies `StandardScaler` fitted on train split, then used on val/test. |
| `transpose` | bool | `false` | Transposes each subject timeseries before further processing. |
| `flatten` | bool | `false` | Flattens each sample from `(P, T)` to 1D. |
| `pad_features` | bool | `false` | Pads last feature dimension to a multiple of 4. |
| `truncate_features` | bool | `false` | Truncates last feature dimension to a multiple of 4. |
| `timepoints_as_samples` | bool | `false` | Treats each timepoint as one sample (reshapes dataset from `(B, P, T)` to `(B x T, P)`). |

Constraints from dataset code:
- `pad_features` and `truncate_features` cannot both be `true`.
- `timepoints_as_samples` and `flatten` cannot both be `true`.

Notes on dataset splitting: the `datasplit_mode` states how to configure splitting, when `none` or `create` is set, the data is split using the `train_split`, `val_split` and `random_seed` parameters. Also, if `create` is set the splitting configuration is saved in the `datasplit_file`. And when the `datasplit_mode` is set as `load` it ignores the splitting parameters and loads the dataset splitting configuration from the file specified in `datasplit_file`.

#### Model support
When it comes to data processing parameters, such as `normalise`, `transpose`, `flatten`, `pad_features`, `truncate_features` and `timepoints_as_samples`, not all architectures support these parameters. All models support the normalisation.

##### `BasicVAE`, `Pinaya2018` and `Perl2023`
One of the parameters `flatten` or `timepoints_as_samples` must be selected, since the sample is expected to be 1D. `transpose`, `pad_features`, `truncate_features` are optional.

##### `AutoencoderKL`
Cannot use parameters `flatten` or `timepoints_as_samples`, since the sample is expected to be 2D. `transpose`, `pad_features`, `truncate_features` are optional, however, the last two might need to be selected if the number of timepoints is not divisible by 4.


### `filter` section (optional)

Used only when `filter.type: BandPassFilter`.

| Key | Type | Required when `BandPassFilter` | Notes |
|---|---|---|---|
| `type` | str | yes | Must be `BandPassFilter`. |
| `tr` | float | yes | Repetition Time (TR) in miliseconds. |
| `flp` | float | yes | Low cutoff frequency. |
| `fhi` | float | yes | High cutoff frequency. |
| `k` | int | yes | Filter order parameter. |
| `remove_artifacts` | bool | yes | Whether to remove artifacts. |
| `apply_demean` | bool | yes | Whether to demean before filtering. |
| `apply_detrend` | bool | yes | Whether to detrend before filtering. |
| `apply_finalDetrend` | bool | yes | Whether to apply final detrend. |

If `filter` is missing or `type` is not `BandPassFilter`, no filter is applied.

## Model
Default location `config/model.yaml`.

Common config parameters:

| Key | Type | Required | Notes |
|---|---|---|---|
| `name` | str | yes | One of: `BasicVAE`, `AutoencoderKL`, `Pinaya2018`, `Perl2023`. |
| `freeze_encoder` | bool | recommended yes | Used only when `load_path` is provided. |
| `reset_decoder` | bool | recommended yes | Used only when `load_path` is provided. |
| `load_path` | str | no | If set, loads pretrained state dict before training. |

Notes:
- `freeze_encoder`/`reset_decoder` are called only inside the `load_path` branch.
- `freeze_encoder` and `reset_decoder` methods currently only exist in `BasicVAE`.

### Model-specific keys

#### `BasicVAE`

| Key | Type | Default if missing |
|---|---|---|
| `hidden_dims` | list[int] | `[1024, 512, 256, 128]` |
| `latent_dim` | int | `32` |

Input dimension is inferred from prepared data and passed automatically.

#### `AutoencoderKL`

| Key | Type | Default if missing |
|---|---|---|
| `num_res_blocks` | int | `1` |
| `channels` | list[int] | `[64, 128, 256]` |
| `attention_levels` | list[bool/int] | `[false, false, false]` |
| `latent_channels` | int | `8` |
| `norm_num_groups` | int | `32` |
| `norm_eps` | float | `1e-6` |

`spatial_dims=1`, `in_channels=input_dim[0]`, `out_channels=input_dim[0]` are set in code.

#### `Pinaya2018`

| Key | Type | Default if missing |
|---|---|---|
| `hidden_dims` | list[int] | `[1024, 256]` |
| `latent_dim` | int | `32` |
| `dropout` | float | `0.0` |
| `use_batchnorm` | bool | `false` |
| `final_activation` | str or null | `null` |

`final_activation` accepted values: `null`, `"sigmoid"`, `"tanh"`.

#### `Perl2023`

| Key | Type | Default if missing |
|---|---|---|
| `latent_dim` | int | `10` |
| `hidden_dims` | list[int] | `[256, 128]` |
| `dropout` | float | `0.0` |
| `use_layernorm` | bool | `true` |
| `recon_distribution` | str | `"gaussian"` |

`recon_distribution` accepted values: `"gaussian"` or `"bernoulli"`.

## Training
Default location `config/training.yaml`.

### Common `training` keys (all models)

| Key | Type | Required | Notes |
|---|---|---|---|
| `num_epochs` | int | yes | Number of training epochs. |
| `learning_rate` | float | yes | Adam learning rate. |
| `save_dir` | str | yes | Directory where best model checkpoint is written. |
| `loss_params` | list[dict] | no | Flattened into a single dict before being passed to `model.set_loss_fn_params(...)`. |

`loss_params` format expected by current code:

```yaml
training:
  loss_params:
    - key_a: value_a
    - key_b: value_b
```

### `loss_params` by model

#### `BasicVAE`
- `loss_per_feature` (bool, default `true`)
- `kld_weight` (float, default `1.0`)

#### `AutoencoderKL`
- `loss_per_feature` (bool, default `true`)
- `kld_weight` (float, default `1.0`)

#### `Pinaya2018` has no loss function parameters

#### `Perl2023`
- `beta` (float, default `1.0`)
- `recon_distribution` (str, default `"gaussian"`, values: `"gaussian"` or `"bernoulli"`)
