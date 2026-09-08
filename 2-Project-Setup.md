Click 'New project' and give it a name

<img width="600" alt="image" src="https://github.com/user-attachments/assets/98324776-831c-4f3b-9e7d-01d178e635c9" />

Click 'Settings' to bring up the project settings; you must specify a model structure before starting, but otherwise everything else can be left as defaults. Note that the model structure should not be changed after you start creating annotations, however all other settings can be altered after building your annotation database.

## Model structure

<p align="center"> <img width="550" alt="BehaveAI structure" src="https://github.com/user-attachments/assets/1e00ffda-7c52-4388-9a9b-fa35c5294f05" /> </p>

_Overview of the BehaveAI framework's static and motion streams, hierarchical model structure, and classifier integration_

The BehaveAI framework uses two streams of video information, still (_static_) frames, and false-colour-motion (_motion_) frames. Within these, [primary classifiers](#simple-tracking-example) (either motion or static) detect and classify objects across entire frames. You must specify at least one primary classifier, but can specify multiple across both motion and static streams. These can encompass both the same target in different motion states (e.g. stationary vs flying bird), and different targets in their respective motion states (e.g. flying bird vs swimming fish). The aim here is to make _detection_ as easy as possible for the classifier (some things are easier to see with motion, others static), while incorporating target types desired by the user.

You can then optionally use secondary classifiers to identify features within primary classes (making your model hierarchical). Two or more secondary classes are required (e.g. male and female). When you specify these, anything found by a primary classifier will be cropped and sent to the secondary classifier (e.g. male vs female classification for the primary class of a stationary bird). This can allow you to separate the tasks of _detection_ and _classification_. See the fly example for a somewhat complex mix. There is nuance to utilising these settings effectively. You might not want all primary classes to be sent to a secondary classifier, such as a fly in flight (its wings are a blur, so it's not possible to determine the sex, so flying flies are ignored by the secondary classifiers). For the highest computational efficiency, specify a single primary class and let the secondary classifiers (which are much faster as they use cropped regions) do more work.

**Note that once you've started annotating your videos and building a dataset you cannot alter the model structure.**

<img width="800" alt="image" src="https://github.com/user-attachments/assets/fcb6dcbc-f725-4e1d-89d1-1e4cdb0cd220" />

_Example of a basic model structure for tracking moths with a single primary motion class "moth" with the hotkey 'm' and green colour_

<img width="800" alt="image" src="https://github.com/user-attachments/assets/6aa52e69-77ac-4808-9644-92fd7192e8fc" />

_Example of a complex model structure matching the semaphore fly example that records the behaviour and sex of each fly_

Enabling **Ignore secondary** for any primary class will mean that class is not sent on to the secondary classifiers. e.g. as above, a fly in flight cannot easily be sexed, so the secondary male vs female is ignored. You can change this after building your annotation set.

Enabling **Motion blocks static** means that a grey box is drawn over any primary motion class in the static frame. e.g. in the fly example, a walking fly (detected from motion) looks a lot like a resting fly (detected from static appearance). We don't want the static model to learn to avoid walking flies (as they will often be visually identical to resting flies), so enabling this will shield the training from all these examples. Likewise, **Static blocks motion** does the opposite. You can alter these settings after building your annotation dataset and re-train your models.

## Video paths

Projects are given a default working directory in the BehaveAI/projects/ sub-directory. Under default settings BehaveAI searches for videos here but you can specify your own directories.

- **Clips** is where the video clips used for annotations (training) are stored. Note that in order to rebuild your annotation datasets in future, all clips should be placed here.
- **Input** directory specifies a directory containing videos that should be used for batch processing.
- **Output** directory holds the videos that have been batch processed and .csv files that contain output data.

## Motion strategy

![Motion Examples 1](https://github.com/user-attachments/assets/fefe09f0-46bc-49f3-b18d-0fa1afdcc48d)

_Example of static and motion frames from the same section of video_

Two different user-selectable motion strategies are available; the ‘_exponential_’ method calculates the absolute difference between the current frame and the previous frames, exponentially smoothing over successive frames to show different temporal ranges in different colour channels. With this mode, a moving object creates a white ‘difference’ image that leaves behind a motion blur that fades from white to blue, to green, to red. Increasing the exponential smoothing weights allows this method to show events further back in time at almost no extra computational cost when running the classifier because there is no need to re-load any previous frames. This mode is better able to convey changes in speed within each frame; accelerating objects will outpace their red tail, creating a blue-to-green streak, while deceleration will allow the red tail to catch up, creating yellow-to-red tails.

The ‘_sequential_’ method uses discrete frames rather than exponential smoothing, with colours coding the differences between the previous 3 frames (white, blue, green and red going back through time respectively), and is suited to classifying movements over this short range of frames while preserving more spatial information (e.g. rather than a smooth tail, an animal’s characteristic wing shapes will remain visible over all four frames). The motion false colour is then optionally blended with the luminance channel to provide greater context – combining motion information with static luminance. The exponential weightings, false-colour composition, and degree of luminance blending are all user-adjustable. Frame skipping can also be used to perform measurements over a larger number of frames (representing a longer time-span) at no additional processing costs (e.g. suited to slow-moving objects whose behaviour is more apparent across a longer span of video).

In certain cases, the motion stream may not be the best option for classifying activities. An example of this is when the camera itself is moving, meaning that all parts of the image will be subject to motion traces from previous frames, thus obscuring behaviours. As such, it is important to use the annotation interface to assess videos via both the motion and static streams, to determine which is most suitable for classifying behaviours.

<img src="https://github.com/user-attachments/assets/60743d69-9e88-4ceb-923c-0b7796f0ce00" width="900"/>

_Examples of the different motion strategies (exponential vs sequential), and the functions of lum_weight and frame_skip across species_

## Model type

You can chose between [YOLO versions](https://github.com/ultralytics/ultralytics/tree/main?tab=readme-ov-file#-documentation) (e.g. YOLO26, YOLOv8 or YOLO11), and [model sizes](https://github.com/ultralytics/ultralytics?tab=readme-ov-file#-models) (e.g. n=nano or s=small). Also specify the number of epochs used for model training.

Enabling NCNN causes the YOLO model to be automatically converted to an NCNN model, which allows for faster processing on CPU architecture. You can enable after building your model and compare

## Oriented bounding boxes & orientation tracking

YOLO can use oriented bounding boxes, but natively these don't actually tell you the object's orientation. In settings select 'Oriented boxes with angles' to switch to oriented bounding boxes where for each detection the output also tells you the angle of the individual. Under the hood, after an object is detected, it uses a special class of secondary model to work out which cardinal direction is the head-end. So we have developed a whole new annotation system that tracks the head-to-tail axis. As above, you can choose the desired YOLO model type and size.

<img width="600" alt="Oriented bounding box with angle selection" src="https://github.com/user-attachments/assets/30e188c5-8248-4498-a835-d10bc0f76a23" />


## Tracking

Options are provided for specifying how detected classes from the motion vs static streams should be combined based on proximity (e.g. when the same object is detected in both motion and static streams). The Kalman filter settings can also be adjusted, which allow the code to keep track of individuals based on their speed and direction.

## Display settings

Adjust the font size and line thickness to suit your display and video resolution.

## Parameter table

These can be altered by clicking _Settings_ or by adjusting each project's _BeahvaAI_settings.ini_ file (found in the project directory).

| Parameter | Range | Description |
|----|----|----|
| primary_motion_classes | Comma-separated list (0=ignore) | List the names of the classifiers (motion & static, primary & secondary) |
| primary_motion_colors | Comma-separated RGB values, separated with semicolons (0=ignore) | Specify the RGB colours associated with each class |
| primary_motion_hotkeys | Comma-separated list of single letters (0=ignore) | Specify which keyboard key to associate with each class for annotation |
| ditto for static and secondary... | | 
| motion_blocks_static | _true_ or _false_ | If enabled, this will hide (grey-out) things annotated in the motion stream from the static stream. Useful to avoid confusing the classifier when you're detecting objects from the motion and static streams simultaneously. Check the annotation output images to see how it works, default _true_ |
| static_blocks_motion | _true_ or _false_ | As above, although unlikely to be as useful because objects generally aren't visible to the motion stream when still, default _false_ |
| ignore_secondary | Comma-separated list matching class names | Specify any classes that should be excluded from secondary classification |
| save_empty_frames | _true_ or _false_ | If true, pressing enter saves frames with no annotations |
| dominant_source | _confidence_, _static_, or _motion_ | Specifies which source should be given priority in video output classification (both are saved in the output .csv file) |
| scale_factor | Proportional range | Scales frames in both annotation and classification - values below 1 reduce image size and increase processing speed, but reduce detail, default 1.0 |
| frame_skip | Integers >= 0 | Skips n frames between each processed frame. 0=normal speed, 1=splits every-other-frame. Higher show motion effects further back in time. |
| motion_threshold | Integers 0-255 | Motion below the threshold is eliminated - can reduce noise, though is typically not required |
| line_thickness | Integer >= 1 | Thickness of lines drawn in the GUI and output videos, default 1, 4k displays/video use 2 |
| font_size | Decimal > 0 | Size of font drawn in GUI and output videos, default 0.5, 4k displays/video use |
| val_frequency | Proportion 0-1 | Specifies the probability that any annotation frame will be sent to the validation (rather than training) dataset, suggested range 0.1-0.2 |
| strategy | _exponential_ or _sequential_ | Specifies motion coding, exponential gives smooth motion tails that fade out, sequential shows movement only in the past 3 frames |
| chromatic_tail_only | 
| expA & expB | Proportion 0-1 | If using exponential mode, specifies the rate of decay for green (expA) and red (expB) tails respectively. Higher values give slower temporal decay of movement (can see back further). Recommended values 0.5 and 0.8, avoid >0.9. For measuring movement further back in time increase _frame_skip_ instead |
| lum_weight | Proportion 0-1 | Higher values blend the static luminance (grey) frame with the motion colour. Values >0 allow both motion and static information to be combined in the same frame | _true_ or _false_ | Default false. If true, it removes the initial white from the difference frame and shows only the colourful tails of the motion track. Useful for preserving more static detail, with motion creating more subtle chromatic tails. Recommend setting _lum_diff_ to 1.0 if enabled. |
| rgb_multipliers | Comma-separated list of 0-255 values | higher values multiply the motion RGB values (making them more saturated), default 4,4,4.
| primary_classifier | Various options from ultralytics | The YOLO model version and size to use. e.g. yolov8s.pt, yolo11s.pt, yolo11n.pt i.e. version 8 or 11, and size (n=nano, s=small, m=medium etc...) note that yolov8 has the 'v' but yolo 11 doesn't. Default yolo11s.pt |
| primary_epochs | Integer | How many training epochs to run, default 50 |
| secondary_classifier | Various options from ultralytics | Similar to above, although secondary classifiers are run from cropped primary classes, so  they use models with the '-cls' suffix. Default yolo11s-cls.pt |
| secondary_epochs | Integer | How many training epochs to run, default 50 |
| use_ncnn | _true_ or _false_ | Default false. If enabled, the YOLO model is automatically converted to an NCNN model, which allows for faster processing on CPU architecture. You can enable after building your model and compare processing speeds with and without this enabled. E.g. results in much faster processing on Raspberry Pis |
| [...]_conf_thresh | Proportion 0-1 | The confidence threshold used to label classes in video output, and add them to the .csv data output (which saves the actual confidence too) |
| match_distance_thresh | Integers > 0 | Threshold below which nearby identified object boxes can be combined between frames, default 200, but should be smaller for low-res video, or higher for HD or fast-moving objects |
| delete_after_missed | Integer > 0 | Number of frames after which temporary IDs should be deleted, higher numbers will track objects that disappear and reappear over longer periods |
| centroid_merge_thresh | Integer > 0 | Merges any two boxes within this pixel radius, default 50, but raise for HD video or larger objects |
| iou_thresh | Proportion 0-1 | IOU threshold intersection of two boxes from static vs motion streams, above which any two boxes are combined. Lower numbers will combine objects with less overlap |
| process_noise_pos | Numeric > 0 | Kalman filter - specifies how erratically objects are likely to be moving (increase if objects move more erratically), default 0.01, but experiment with your own videos, values of 1 work with other videos |
| process_noise_vel | Numeric > 0 | Kalman filter - increase if objects change speed/direction frequently, default 0.1 |
| measurement_noise | Numeric > 0 | Kalman filter - specifies the amount of noise in detections (as opposed to true object movement), increase if detections are noisy/jumpy, default 0.1 but likely requires experiment |
| box_shape | _boxes_ or _oriented_ | Normal boxes or oriented bounding boxes |
|disambiguate_head_tail | _true_ or _false_ | If true, dedicated secondary classifiers are used to calculate oriented boxes' angle (head-end) |




