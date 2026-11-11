BehaveAI requires an annotated dataset of examples of each class in order to train the neural net(s). The more examples you add from a variety of different viewing contexts, the more robust the final model is likely to be. Ideally you should place the videos you intend to use for creating annotations from in the _clips_ sub-directory of your project (e.g. BehaveAI/projects/moths/clips), or adjust the clips path in the settings. Ensuring the videos are in the clips directory will mean that you will be able to change the motion strategy and automatically re-build the annotation dataset. 


![Screenshot from 2026-02-18 13-40-24](https://github.com/user-attachments/assets/d3305a85-e5fe-4683-8eb2-7d33cc214ea0)

_Screenshot of the annotation GUI. The main window is showing the current motion frame (and can switch to static). The right-hand bar shows a zoom view of the current cursor position in static (top right) and motion streams (middle right), and also shows a looping animation of the video covering the same time-frame as the user-selected motion settings (bottom right). The bar at the bottom of the screen highlights the available primary (upper case) and secondary (lower case) classes, together with their associated keys. The trackbar at the bottom of the screen allows seeking through the video_

## Annotation keyboard shortcuts:

| Key/button | Function |
|----|----|
| Mouse left-click | Draw annotation using the currently selected class |
| Mouse right-click OR press ALT/OPTION key plus left-click (MacOS friendly) | Delete selected annotation or grey box |
| User-selected keys (specified in settings file) |  Select the current primary or secondary class |
| Space | Switch between static and motion view |
| Enter | **Save current frame's annotations** - _moving frame before pressing enter will clear any annotations_ |
| G | Draw a grey box to hide elements from training (e.g. when you're not sure and don't want to confuse the classifier either way) |
| Right/left arrow | Next/previous frame |
| SHIFT + right/left | Jump forward/backwards 10 frames |
| CTRL + right/left | Jump to next/previously annotated frame |
| Delete | Deletes the current frame from the annotation dataset (note you need to press 'enter' to accept deletion, see the log window) |

## Initial annotation

- Ensure you are happy with your model structure (because this can't be changed once you start annotating).
- Place videos for annotating in 'clips' directory (or point settings to this directory).
- Select your project and click _Annotate_.
- Load a video and select a frame to label.
- Use the hot-keys you specified in the model structure to select classes (both primary and secondary).
- Draw boxes over everything in this frame that should be labelled. The model will learn to avoid anything in any images that is not labelled. So it's critical that everything is either labelled or covered with a grey box if you want to avoid training for or against (see below).
- Ensure the boxes you draw are as close to the edges of the object as possible. Consider how much of the red 'tail' to include in motion-based annotations, and the point where one behaviour transitions to another. Consistency is the key.
- Once everything in the frame is labelled press _enter_ to save that frame to the annotation dataset (which is saved in the project directory).
- Move on to the next frame you wish to annotate - avoid sampling from very similar frames, try to spread out annotations across varied videos and viewing conditions. Load new videos by exiting and clicking _Annotate_ again.
- Annotated frames show up above the seek bar as a red tick, and you can hop between them by using CTLR + left/right arrow keys. You can alter existing annotations by editing and re-saving them, or using the dataset inspection tool.
- Avoiding annotating the same thing over and over again (to avoid over-fitting, focus on variation). e.g. use grey boxes to hide things in successive annotation frames that aren't changing in appearance.
- Once you have ~20-100 examples of each class annotated consider building an initial model. To do this click the _Train & batch classify_ button. This will train models and enable semi-supervised auto-annotation.

## Auto-annotation
- With your initial model(s) trained, the framework will automatically guess annotations in each frame and show you a confidence value.
- You should now focus your annotation strategy on cases where it makes mistakes or has low confidence. As above, press _enter_ to save frames to the annotation dataset. Add things that it misses (false negatives), remove any incorrect detections (false positives), redraw boxes that are misaligned, and correct objects that are misclassified.
- Add plain background frames (with nothing annotated) in cases where it's falsely detecting elements of the background. This will help the training learn to avoid these cases in future.
- The framework keeps track of the annotation dataset size, and asks whether you'd like to re-train the models after you've added more annotations. Selecting 'yes' will train using this larger dataset, and will also keep backups of the previous models in the project directory.

![Annotation Example 1](https://github.com/user-attachments/assets/97ebd2ef-6c6b-4c80-be7d-8b1c4f45e7c4)

_Example of auto-annotation functionality_

<img width="2245" src="https://github.com/troscianko/BehaveAI/blob/Toshea111-patch-1/BehaveAI%20Examples.png" />

_Examples of common errors revealed through auto-annotation_


If you'd prefer to train the model from scratch rather than retrain your existing model (perhaps also switching between different YOLO version or model sizes), move or rename the relevant model directories that are created in the project directory (e.g. BehaveAI/projects/moths/model_primary_motion, or any other directories starting with 'model'), adjust the settings if you want to try a different model type or different number of epochs, and re-run the training. 

## Oriented bounding box annotation

YOLO oriented bounding boxes (OBBs) allow the classifier to draw oriented boxes, which means they can be packed together more tightly in crowded scenes, and also means there's less background selected (making for more efficient and effective model training). Natively, YOLO doesn't actually measure the angle of the contents of these boxes, so has no way of knowing which end is the head end vs tail end (which is often valuable for animal tracking). So we've introduced a system that can use OBBs, but also uses fast secondary classifiers to work out which orientation the head is pointing. We've built a dedicated annotation system to deal with this, as we now need to specify the head end vs tail end.

<img width="900" alt="oriented bounding box drawing system" src="https://github.com/user-attachments/assets/d2c89aca-2e69-4055-8008-e9300ed4756e" />

The annotation requires three clicks, so is a little slower than normal boxes. The first click must always be the head-end, the second the tail end (defining the main axis of the animal/object's angle). Before the final third click the cursor adjusts the width of the box, and holding SHIFT on the keyboard allows you to shift the box left and right on this axis. The aim is to set up the axis accurately and ensure the entire animal is within the bounding box as closely as possible. In this mode, the final CSV output file includes each object's angle (in degrees) and OBB coordinates.


## Grey boxes

Videos containing multiple animals/targets will often include examples that aren't changing/moving. Given each annotation frame must have everything labelled, this would often result in over-fitting the model with repeated frames of the same thing in the same place. For example, a resting animal in a scene of otherwise moving animals would be entered more often than is useful, making the model fixated on this instance of that particular animal. To avoid this, we have introduced the 'grey box' function that allows you to draw grey boxes over sections of frames to hide them from training.

Grey boxes should not be used for those transition points between two classes (e.g. behaviour switching from one to another), you should decide this in each case. However, there will be cases where you don't want to train the model either to learn to find examples like this, or avoid them. e.g. a partially occluded individual, a reflection, or cases where you as the annotator aren't sure.

## Editing/deleting/duplicating annotation datasets

Clicking _Inspect Dataset_ from the BehaveAI launcher will open a tool that shows you the labelled/annotated frames in your current dataset. You can use this to check that all your annotations are correct, and delete or adjust them. The functionality is much the same as the annotation tool above, flipping between motion and static frames. It shows images from the training and validation datasets. Sometimes during annotation you might find that your threshold for discriminating between two classes of something shifts slightly (we learn more as we encounter more borderline cases). This tool lets you go back and undo any errors made early on in the annotation process.

Annotations are saved to you project's working directory (e.g. BehaveAI/projects/moths/annot_motion and annot_static, annot_motion_crop, and annot_static_crop). You'll notice that the database is split into images, labels, and masks (the grey boxes). Files are named based on video filename and frame number. You can delete/modify/copy these databases or files inside them, but be aware that if you delete an image you should also delete the corresponding label and grey box files.

You can copy entire projects to make backups. e.g. go to BehaveAI/projects/moths/, duplicate this entire directory with a new name in the projects directory and work on it independently from the original. However, note that copying the entire project will also copy the settings file with its video directories (clips, input and output). So you might want to change these manually in settings.

## Altering settings post-annotation

Assuming the training videos are in the 'clips' directory, you can alter the settings after building your annotation dataset. For example, you might decide to try out a different colour-from-motion strategy to see which works best. This is straightforward, just alter the settings and when confirming the new settings it will ask whether to re-build the annotation dataset if required. This is done using the videos in the clips directory, so they need to be present, and have their original filenames for the frame lookup code to work. This step will also backup any existing trained models and will build new models when you next click _Train & batch classify_.

### Exceptions to altered settings
- Model structures (the number and names of classes) cannot be altered once youve started annotating, other than changing hotkey bindings and colours.
- Secondary motion annotations are not automatically rebuilt as of version 1.3 (we'll add this soon).