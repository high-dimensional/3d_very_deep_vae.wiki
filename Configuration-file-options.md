| Key                         | Type  | Constraints | Required | Default | Description                       
|-----------------------------|-------|-------------|----------|---------|------------------------------------------
| `total_epochs`              | int   | > 0         | True     |         | Total number of epochs to train model for
| `batch_size`                | int   | > 0         | True     |         | Number of training points in each minibatch
| `nii_target_shape`          | list[int] | >0, power of 2, length == 3 | True | | Resolution of training images along each dimension
| `latents_per_channel`       | list[int] | >0, length == log2(resolution) + 1? | True  | | Misnomer! Should be ‘latent_feature_maps_per_resolution’. Number of latent feature maps at each resolution.
| `channels_per_latent`       | list[int] | >0, length == log2(resolution) + 1? | True  | | Number of output channels per latent feature map.
| `channels`                  | list[int] | >0, length == log2(resolution) + 1? | True  | | Number of output channels in the encoder’s Resnet blocks
| `kernel_sizes_bottom_up`    | list[int] | >0, length == log2(resolution) + 1? | True  | | The encoder’s kernel (filter) side lengths
| `kernel_sizes_top_down`     | list[int] | >0, length == log2(resolution) + 1? | True  | | The decoder’s kernel (filter) side lengths
| `channels_hidden`           | list[int] | >0, length == log2(resolution) + 1? | True  | | Number of intermediate channels in the encoder’s Resnet blocks
| `channels_top_down`         | list[int] | >0, length == log2(resolution) + 1? | True  | | Number of output channels in the decoder’s Resnet blocks
| `channels_hidden_top_down`  | list[int] | >0, length == log2(resolution) + 1? | True  | | Number of intermediate channels in the decoder’s Resnet blocks
| `warmup_iterations`         | int   | > 0         | False    | 50      | Iterations to wait before skipping excessively large gradient updates
| `plot_recons_period`        | int   | > 0         | False    | 1       | Frequency (in epochs) with which to plot reconstructions
| `subjects_to_plot`          | int   | > 0         | False    | 4       | Number of subjects to include when plotting reconstructions
| `validation_period`         | int   | > 0         | False    | 1       | Frequency (in epochs) with which to evaluate the model on the validation set
| `save_period`               | int   | > 0         | False    | 1       | Frequency (in epochs) with which to save checkpoints
| `l2_reg_coeff`              | float | > 0         | False    | 1e-4    | Coefficient scaling L2 regularization term in objective
| `learning_rate`             | float | > 0         | False    | 1e-3    | Scalar controlling magnitude of stochastic gradient steps
| `train_frac`                | float | in [0,1]    | False    | 0.95    | Fraction of data to use for training with remainder used for validation
| `gradient_clipping_value`   | float | > 0         | False    | 1e2     | Upper limit for the gradient norm, used when clamping before applying gradient updates
| `gradient_skipping_value`   | float | > 0         | False    | 1e12    | If the gradient norm exceeds this value, skip that iteration’s gradient update
| `sequence_type`             | str   | {"flair", "dwi"} | False | "flair" | HMMM. THIS IS DEPRECATED: FIRST STEP TO REMOVING IT WOULD BE TO ALWAYS SET IT TO ‘flair’... (We do not here vary the architecture based on the imaging modality…) 
| `likelihood`                | str   | {"Gaussian", ?} | False    | "Gaussian" | Choice of likelihood function. I’M NOT SURE IF ANYTHING OTHER THAN ‘Gaussian’ IS (FULLY) IMPLEMENTED HERE!
| `variance_hidden_clamp_bounds` | list[float] | Positive | False | `[0.001, 1]` | Lower and upper bound on the variance of the prior and posterior Gaussian distributions of the latent variables
| `variance_output_clamp_bounds` | list[float] | Positive | False | `[0.01, 1]`  | Lower and upper bound on the Gaussian distribution of the input given the latent
| `latents_per_channel_weight_sharing` | str \| list[bool] | {"none", "all"} or length = ? | False | "none" |
| `latents_to_use`                     | str \| list[bool] | {"none", "all"} or length = ? | False | "all"  |
| `latents_to_optimise`                | str \| list[bool] | {"none", "all"} or length = ? | False | "all"  |
| `half_precision`            | bool  |             | False    | False   | Whether to train model using 16-bit floating point precision
| `print_model`               | bool  |             | False    | False   | Whether to display text representation of model at start of training
| `use_tanh_output`           | bool  |             | False    | True    |
| `new_model`                 | bool  |             | False    | True    |
| `use_abs_not_square`        | bool  |             | False    | False   |
| `plot_gradient_norms`       | bool  |             | False    | True    |
| `apply_mask_in_input_space` | bool  |             | False    | False   |
| `include_mask_in_loader`    | bool  |             | False    | False   |
| `resume_from_checkpoint`    | bool  |             | False    | False   |
| `restore_optimiser`         | bool  |             | False    | True    |
| `keep_every_checkpoint`     | bool  |             | False    | True    |
| `predict_x_var`             | bool  |             | False    | True    |
| `use_precision_reweighting` | bool  |             | False    | False   |
| `verbose`                   | bool  |             | False    | True    |
| `bottleneck_resnet_encoder` | bool  |             | False    | True    |
| `normalise_weight_by_depth` | bool  |             | False    | True    |
| `zero_biases`               | bool  |             | False    | True    |
| `use_rezero`                | bool  |             | False    | False   |
| `veto_batch_norm`           | bool  |             | False    | True    |
| `veto_transformations`      | bool  |             | False    | False   |
| `use_nii_data`              | bool  |             | False    | True    |
| `nifti_standardise`         | bool  |             | False    | True    |
| `shuffle_niftis`            | bool  |             | False    | False   |
| `save_recons_to_mat`        | bool  |             | False    | False   |
| `use_DDP`                   | bool  |             | False    | True    |
| `convolutional_downsampling` | bool |             | False    | False   |
| `predict_x_var_with_sigmoid` | bool |             | False    | True    |
| `base_recons_on_train_loader` | bool|             | False    | False   |
| `only_use_one_conv_block_at_top` | bool |         | False    | False   |
| `separate_hidden_loc_scale_convs` | bool |        | False    | False   |
| `separate_output_loc_scale_convs` | bool |        | False    | False   |
| `discard_abnormally_small_niftis` | bool |        | False    | True    |
| `apply_augmentations_to_validation_set` | bool |  | False    | False   |
| `visualise_training_pipeline_before_starting` | bool | | False | True  |


## Options for specifying model architecture

Bottom-up graph

  * `channels`
  * `channels_hidden`
  * `kernel_sizes_bottom_up`

Top-down graph

  * `channels_top_down`
  * `channels_hidden_top_down`
  * `channels_per_latent`
  * `latents_per_channel`
  * `kernel_sizes_top_down`
