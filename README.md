<h2>TensorFlow-FlexUNet-Image-Segmentation-Liver-Tumor-CT (2026/12/14)</h2>
Sarah T. Arai<br>
Software Laboratory antillia.com<br><br>
This is the first experiment of Image Segmentation for <b>Liver-Tumor-CT</b>
 based on
our <a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model">TensorFlowFlexUNet Model</a>
 (<b>TensorFlow Flexible UNet Image Segmentation Model for Multiclass</b>) and a 384x384-pixel cropped PNG 
<a href="https://drive.google.com/file/d/1kA1HXIggZcUPSeN7K79rG6KSL1kW3SOZ/view?usp=sharing">
<b>Liver-Tumor-CT-ImageMask-Dataset.zip
</b>
</a> (<a href="https://opendatacommons.org/licenses/dbcl/1-0/">Database Contents License (DbCL)</a>)
which was derived by us from the following Kaggle dataset:<br><br>
<a href="https://www.kaggle.com/datasets/prathamgrover/3d-liver-segmentation">
3D Liver segmentation
</a> by Pratham Grover.
<br><br>
<hr>
<b>Actual Image Segmentation for Liver-Tumor-CT Images of 384x384 pixels</b><br>
As shown below, the inferred masks resemble the ground-truth masks except for the third case. <br>
<br>
<b>class_color_map={Liver: yellow, Tumor: dark_red}</b><br>
<table>
<tr>
<th width="320" height="auto">Input: image</th>
<th width="320" height="auto">Mask (ground_truth)</th>
<th width="320" height="auto">Prediction: inferred_mask</th>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/mini_test/images/10013_133.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/mini_test/masks/10013_133.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/mini_test_output/10013_133.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/mini_test/images/10102_86.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/mini_test/masks/10102_86.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/mini_test_output/10102_86.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/mini_test/images/10096_123.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/mini_test/masks/10096_123.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/mini_test_output/10096_123.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<h3>1. Dataset Citation</h3>
The dataset used here was derived from the following Kaggle dataset:<br><br>
<a href="https://www.kaggle.com/datasets/prathamgrover/3d-liver-segmentation">
3D Liver segmentation
</a> by Pratham Grover.
<br><br>
The following explanation was taken from the website above.
<br><br>
Use this dataset for segmenting the liver tumor in 3D scans. The imagesTr files contains nifti images which are input for this image. Each nifti image contains multiple 2D slices of a single scan.
labelsTr contains the output for the corresponding input specifying where the tumor is localised.
<br><br>
<b>License</b><br>
<a href="https://opendatacommons.org/licenses/dbcl/1-0/">Database Contents License (DbCL)</a>
<br>
<br>
This is a resized dataset of the original <b>Task03_Liver</b> of 
<a href="http://medicaldecathlon.com/dataaws/">Medical Segmentation Decathlon</a>
<br><br>
<h3>
2. Liver-Tumor-CT ImageMask Subset
</h3>
<h3>2.1 Download ImageMask Dataset</h3>
 If you would like to train this Liver-Tumor-CT Segmentation model,
 please download our ImageMaskDataset from the Google Drive:  
 <a href="https://drive.google.com/file/d/1kA1HXIggZcUPSeN7K79rG6KSL1kW3SOZ/view?usp=sharing">
Liver-Tumor-CT-ImageMask-Subset.zip</a>.
Expand the downloaded and put it under the <b>./dataset</b> folder.
<br>
<pre>
./dataset
└─Liver-Tumor-CT
    ├─test
    │   ├─images
    │   └─masks
    ├─train
    │   ├─images
    │   └─masks
    └─valid
        ├─images
        └─masks
</pre>
<br>
<b>Liver-Tumor-CT Statistics</b><br>
<img src ="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/Liver-Tumor-CT_Statistics.png" width="384" height="auto"><br>
<br>
As shown above, the number of images in the training and valid datasets is large enough to use for the
 training set of our segmentation model.
<br>
<br>
<<h3>2.2 Train Sample Images and Masks</h3>
<b>Train_sample_images</b><br>
<img src="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/asset/train_images_sample.png" width="1024" height="auto">
<br>
<b>Train_sample_masks</b><br>
<img src="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/asset/train_masks_sample.png" width="1024" height="auto">
<br>
<h3>
3. Train TensorFlowFlexUNet Model
</h3>
 We trained the Liver-Tumor-CT TensorFlowFlexUNet model using the following
<a href="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/train_eval_infer.config"> <b>train_eval_infer.config</b></a> file. <br>
Please move to ./projects/TensorFlowFlexUNet/Liver-Tumor-CT and run the following bat file.<br>
<pre>
>1.train.bat
</pre>
This runs the following command.<br>
<pre>
</pre>
<hr>
<b>Model parameters</b><br>
Defined a small <b>base_filters=16 </b> and large <b>base_kernels=(11,11)</b> for the first Conv Layer of Encoder Block of 
<a href="./src/TensorFlowFlexUNet.py">TensorFlowFlexUNet.py</a> 
and a large <b>num_layers=8</b> (including a bridge between Encoder and Decoder Blocks).
<pre>
[model]
; You may specify your own UNet class derived from our TensorFlowFlexModel
model         = "TensorFlowFlexUNet"
generator     =  False
image_width    = 384
image_height   = 384
image_channels = 3
num_classes    = 3
base_filters   = 16
base_kernels   = (11,11)
num_layers     = 8
dropout_rate   = 0.05
dilation       = (3,3)
</pre>
<b>Learning rate</b><br>
Defined a small learning rate.  
<pre>
[model]
learning_rate  = 0.00007
</pre>
<b>Loss and metrics functions</b><br>
Specified "categorical_focal_dice_loss" and <a href="./src/dice_coef_multiclass.py">"dice_coef_hybrid"</a>.<br>
<pre>
[model]
loss           = "categorical_focal_dice_loss"
metrics        = ["dice_coef_hybrid"]
hybrid_alpha   = 1.6
hybrid_beta    = 0.4
</pre>
<b>Dataset class</b><br>
Specifed <a href="./src/ImageCategorizedMaskDataset.py">ImageCategorizedMaskDataset</a> class.<br>
<pre>
[dataset]
class_name    = "ImageCategorizedMaskDataset"
</pre>
<br>
<b>Learning rate reducer callback</b><br>
Enabled the learning_rate_reducer callback and a small reducer_patience.
<pre> 
[train]
learning_rate_reducer = True
reducer_factor     = 0.4
reducer_patience   = 4
</pre>
<b>Early stopping callback</b><br>
Enabled early stopping callback with the patience parameter.
<pre>
[train]
patience      = 10
</pre>
<b>RGB Color map</b><br>
Specified RGB color map dict for Liver-Tumor-CT 3 classes.<br>
<pre>
[mask]
mask_datatype= "categorized"
mask_file_format = ".png"
;Liver-Tumor-CT RGB color map dict for 1+2 classes.
;                    Liver: yellow,  Tumor: dark_red
rgb_map = {(0,0,0):0, (255,255,0):1, (210, 20, 20):2, }
</pre>
<b>Epoch change inference callback</b><br>
Enabled <a href="./src/EpochChangeInferencer.py">epoch_change_infer callback</a></b>.<br>
<pre>
[train]
epoch_change_infer       = True
epoch_change_infer_dir   =  "./epoch_change_infer"
num_infer_images         = 6
</pre>

By using this callback, on every epoch change, the inference procedure can be called
 for 6 images in the <b>mini_test</b> folder. This will help you confirm how the predicted mask changes 
 at each epoch during your training process.<br> 
<br> 
<!--
As shown below, early in the model training, the predicted masks from our FlexUNet segmentation model showed 
discouraging results.
 However, as training progressed through the epochs, the predictions gradually improved. 
 <br> 
<br>
-->
<b>Epoch_change_inference output at starting (epoch 1,2,3)</b><br>
<img src="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/asset/epoch_change_infer_at_start.png" width="1024" height="auto"><br>
<br>
<b>Epoch_change_inference output at middlepoint (epoch 23,24,25)</b><br>
<img src="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/asset/epoch_change_infer_at_middle.png" width="1024" height="auto"><br>
<br>
<b>Epoch_change_inference output at ending (epoch 48,49,50)</b><br>
<img src="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/asset/epoch_change_infer_at_end.png" width="1024" height="auto"><br>
<br>
In this experiment, the training process was terminated at epoch 50.<br>
<img src="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/asset/train_console_output_at_epoch50.png" width="1024" height="auto"><br>
<br>
<a href="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/eval/train_metrics.csv">train_metrics.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/eval/train_metrics.png" width="520" height="auto"><br>
<br>
<a href="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/eval/train_losses.csv">train_losses.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/eval/train_losses.png" width="520" height="auto"><br>
<br>
<h3>
4. Evaluation
</h3>
Please move to <b>./projects/TensorFlowFlexUNet/Liver-Tumor-CT</b> folder,
and run the following bat file to evaluate the TensorFlowUNet model for Liver-Tumor-CT.<br>
<pre>
>./2.evaluate.bat
</pre>
This runs the following command.
<pre>
>python ../../../src/TensorFlowFlexUNetEvaluator.py ./train_eval_infer.config
</pre>

Evaluation console output:<br>
<img src="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/asset/evaluate_console_output_at_epoch50.png" width="1024" height="auto">
<br><br>Image-Segmentation-Liver-Tumor-CT

<a href="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/evaluation.csv">evaluation.csv</a><br>
The loss (categorical_focal_dice_loss) on this Liver-Tumor-CT/test was not low, 
and dice_coef_hybrid was not high, as shown below.
<br>
<pre>
categorical_focal_dice_loss,0.0253
dice_coef_hybrid,0.9078
</pre>
<br>
<h3>
5. Inference
</h3>
Please move to <b>./projects/TensorFlowFlexUNet/Liver-Tumor-CT</b> folder
and run the following bat file to infer segmentation regions for images using the trained TensorFlowUNet model for Liver-Tumor-CT.<br>
<pre>
>./3.infer.bat
</pre>
This runs the following command.
<pre>
>python ../../../src/TensorFlowFlexUNetInferencer.py ./train_eval_infer.config
</pre>
<hr>
<b>mini_test_images</b><br>
<img src="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/asset/mini_test_images.png" width="1024" height="auto"><br>
<b>mini_test_mask(ground_truth)</b><br>
<img src="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/asset/mini_test_masks.png" width="1024" height="auto"><br>

<hr>
<b>Inferred test masks</b><br>
<img src="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/asset/mini_test_output.png" width="1024" height="auto"><br>
<br>
<hr>
<b>Enlarged images and masks for Liver-Tumor-CT Images of 384x384 pixels</b><br>
As shown below, the inferred masks look similar to the ground truth masks.<br>
<br>
<b>class_color_map={Liver: yellow, Tumor: dark_red}</b><br>
<br><br>
<table>
<tr>
<th width="320" height="auto">Image</th>
<th width="320" height="auto">Mask (ground_truth)</th>
<th width="320" height="auto">Inferred-mask</th>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/mini_test/images/10013_133.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/mini_test/masks/10013_133.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/mini_test_output/10013_133.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/mini_test/images/10026_105.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/mini_test/masks/10026_105.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/mini_test_output/10026_105.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/mini_test/images/10027_110.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/mini_test/masks/10027_110.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/mini_test_output/10027_110.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/mini_test/images/10055_17.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/mini_test/masks/10055_17.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/mini_test_output/10055_17.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/mini_test/images/10103_130.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/mini_test/masks/10103_130.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/mini_test_output/10103_130.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/mini_test/images/10111_109.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/mini_test/masks/10111_109.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Liver-Tumor-CT/mini_test_output/10111_109.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<br>
<h3>
References
</h3>
<b>1. Automated segmentation of liver segment on portal venous phase 
MR images using a 3D convolutional neural network</b><br> 
Xinjun Han, Xinru Wu, Shuhui Wang, Lixue Xu, Hui Xu, Dandan Zheng, Niange Yu,<br>
 Yanjie Hong, Zhixuan Yu, Dawei Yang & Zhenghan Yang<br>
<a href="https://link.springer.com/article/10.1186/s13244-022-01163-1">
https://link.springer.com/article/10.1186/s13244-022-01163-1</a>
<br>
<br>
<b>2. Comparative Study of UNet-based Architectures for Liver Tumor</b><br>
 Segmentation in Multi-Phase Contrast-Enhanced Computed Tomography<br>
Doan-Van-Anh Ly, Thanh-Hai Le, Thi-Thu-Hien Pham<br>
<a href="https://arxiv.org/html/2510.25522v5">https://arxiv.org/html/2510.25522v5</a>
<br><br>
<b>3. Comprehensive multi-phase 3D contrast-enhanced CT imaging for primary liver cancer</b><br>
Jiawei Luo, Xiaoyu Wan, Jinchao Du, Li Liu, Ling Zhao, Xin Peng, Min Wu, Shixin Huang & Xixi Nie<br>
<a href="https://www.nature.com/articles/s41597-025-05125-2">https://www.nature.com/articles/s41597-025-05125-2</a>
<br><br>
<b>4. TensorFlow-FlexUNet-Image-Segmentation-3Dircadb1.1-Liver-Tumor</b><br>
Toshiyuki Arai<br>
<a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-3Dircadb1.1-Liver-Tumor">
https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-3Dircadb1.1-Liver-Tumor</a>
<br><br>
<b>5. TensorFlow-FlexUNet-Image-Segmentation-CECT-Liver-Tumor-PVP</b><br>
Toshiyuki Arai<br>
<a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-CECT-Liver-Tumor-PVP">
https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-CECT-Liver-Tumor-PVP
</a>
<br><br>
<b>6. TensrFlow-FlexUNet-Image-Segmentation-Model</b><br>
Toshiyuki Arai<br>
<a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model">
https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model
</a>
<br><br>
