Once you've got an initial annotation dataset (e.g. 20-100 labels of each class), click _Train & batch classify_ in the launcher. This will automatically start training models from your initial annotation files. The script will also download a YOLO base model, so you need internet access (or pre-download the relevant [initial weights file](https://github.com/ultralytics/ultralytics/tree/main?tab=readme-ov-file#-models) and drop it into the project's working directory). With a small annotation set, training should be quite fast even without GPU acceleration (minutes). This will create an initial model, and you can see that the model and the YOLO performance data are placed into a new folder in your working directory. Have a look at the output and don't worry if it's not performing amazingly at this stage.

Follow the auto-annotation workflow to build a larger annotation set, and go through successive rounds of annotation and training until you're getting the performance required. 

## Assessing model quality

Models are created in your project's working directory, each with its own subdirectory starting with 'model_'. e.g this 'flies' example is found in BehaveAI/projects/flies/. Each model provides a range of figures and data on its performance. e.g. here's the confusion matrix for the flies exmaple (found in BehaveAI/projects/flies/model_primary_motion/train/confusion_matrix_normalized.png):

<img width="800" alt="image" src="https://github.com/user-attachments/assets/8b04dedb-51d0-4f60-8947-7d50c80e6faa" />

_Normalised confusion matrix for the fly example's primary motion classifier. Note that it is correctly classifying over 94% of instances of the three classes (walk, fly, display), and is making very few false positive errors (see the non-normalised version of this figure for total counts). This performance is tested using the validation dataset, so are more independent of the training process_

You'll also find a 'results.csv' file for each model that shows various metrics for each epoch of training. The final numbers for 'precision' and 'recall' are useful for reporting overall model performance (0.895 and 0.893 in this example).

See the [YOLO documentation](https://github.com/ultralytics/ultralytics) for further detail.

There's no absolute recommended cut-off value for model performance. Any model will make errors, and users must judge whether the level or error is acceptable/usable, and (perhaps more importantly with large datasets) consider how this error might systematically bias the findings. Note that you can manually alter the confidence thresholds to adjust the error (either accepting lower confidence to make it less likely to miss things, but more likely to have false positives), or raise the confidence so that only high-confidence targets are accepted and there's a higher risk of false negatives (missing targets that are there). As with any model, don't expect it to perform well under conditions that are different from those of the training dataset.

## Batch processing

Once you're happy with the model, copy the videos you want to process to the 'input' directory in the project directory (e.g. BehaveAI/projects/moths/input), or select your own path in the settings. Click _Train & batch classify_ from the launcher. This will update/retrain the models if necessary, and will then run inference on all of the videos in your 'input' directory, outputting the results as a .csv file that details all the detections frame-by-frame, together with confidence scores, class hierarchies, and tracking IDs. You might want to play with the Kalman filter and confidence threshold parameters to improve tracking performance. You can adjust them to specify how fast objects can change direction, how much underlying noise there is in the positional accuracy, how confident the model needs to be to accept detections, and how much objects can overlap before they are treated as a single entity.