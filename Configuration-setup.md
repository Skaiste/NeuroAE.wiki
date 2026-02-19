The configuration files are `.yaml` files

## Data
Default location `config/data.yaml`
```yaml
data:
  batch_size: 16
  flatten: true             # flattens data from (regions, timepoints) to (features,)
  groups: [HC, MCI, AD]     # selected clinical groups
  normalize: true           # normalises using z-score (StandardScaler)
  random_seed: 42
  train_split: 0.7
  transpose: false          # transposes data from (regions, timepoints) to (timepoints, regions)
  val_split: 0.15
  pad_features: false       # pads timepoints to the closest n divisible by 4
  truncate_features: false  # truncates timepoints to the closest n divisible by 4

filter:
  type: BandPassFilter
  tr: 3000
  k: 2
  fhi: 0.08
  flp: 0.01
  apply_demean: true
  apply_detrend: true
  remove_artifacts: true
  apply_finalDetrend: false

```

## Model
Default location `config/model.yaml`
``` yaml
model:
  freeze_encoder: false      # prevents encoder parameters from being trained
  reset_decoder: false       # starts decoder training from scratch
  name: Pinaya2018           # name of the model, currently available: BasicVAE, AutoencoderKL, Pinaya2018
```
Each available model has it's own set of parameters"
### BasicVAE
```yaml
  hidden_dims: [512, 128]
  latent_dim: 32
```
### Pinaya2018
```yaml
  hidden_dims: [512, 128]
  latent_dim: 32
```
### AutoencoderKL
```yaml
  channels: [64, 128, 256]
  attention_levels: [False, False, False]
  latent_channels: 8
```
## Training
Default location `config/training.yaml`
```yaml
training:
  learning_rate: 1e-4
  num_epochs: 80
  save_dir: ./models
  loss_function: mse_loss
  loss_params:
  - loss_per_feature: true
  - kld_weight: 1
```