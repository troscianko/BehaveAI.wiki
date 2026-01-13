The BehaveAI framework supports live (also termed 'edge') image processing, meaning it can perform its full hierarchical inference and tracking processes on real-time video input.

The general process is the same as conventional batch processing use: start a new project, specify your model structure, assemble some training clips, annotate, train and auto-annotate from these clips, then use the final model for live/edge processing. BehaveAI contains all of the functions required to do this with just a webcam.

## Live workflow

### Create a project

Create a new project as usual, and specify the model structure. Remember that this model structure can't be changed once you start building your annotation dataset, so think carefully and experiment with different structures. If you want to try a different structure you can create a new project and copy across the clips (or specify a shared clips directory).

### Live user interface

<img width="900" alt="image" src="https://github.com/user-attachments/assets/92ed6d26-1d7e-40af-ad9c-82f36222f992" />

Click the 'Live' button to bring up the live interface. This will scan for available cameras (e.g. USB webcam), and if you're running on a Raspberry Pi (tested on RPi5 with Raspberry pi OS) will show the picamera2 CSI camera if available, and will install the necessary library.

Select your camera and the desired resolution. Note that the resolution requested might not be available by your camera, in which case it should negotiate the nearest available settings. We find that there is considerable variation between camera resolutions and framerates, so try out different combinations.

### Training video recording

You can either supply your own pre-recorded videos, or record them manually using the 'Manual recording (clips)' checkbox in the user interface. Ticking this box will save video clips to your specified 'clips' directory (by default this is in BehaveAI/projects/PROJECT_NAME/clips). Note that on slower systems or with large video dimensions the processing load of the inference slows down the effective framerate. e.g. an RPi5 at 640x480 video can process at 11 frames-per-second. We ideally want the annotation dataset to use the same framerate as the final classifier, so we recommend setting the 'Throttle FPS' to match this anticipated speed.

### Annotation & model training

Once you've got a bank of training videos, the process matches the general framework's workflow. Click 'Annotate' and go through your videos, labelling the required objects/behaviours etc... Once you've got about 20-100 labels for each class train an initial model, and switch to auto-annotation. Repeat this process until you're happy with the performance across the widest possible range of viewing scenarios.

### Live deployment

If you're happy with the performance of the model, go back to the 'Live' interface, set your camera to match the settings used for the annotation dataset and enable the 'Enable classifier'. This will start processing the input footage. If you enable 'Record on detection (output)' it will now record video output whenever the classifier detects anything in the video. Detections are broken into different video files, but within a session a single tracking/data .CSV file is created (the same as batch processing), specifying what is detected where, when, and with what confidence. Toggle the 'Show detection in recordings' to either record plain video output, or output that shows detections with boxes and labels. Videos and .CSV files are saved to the 'output' directory (you can manually specify the location of the output directory in settings).

### Optimising performance - NCNN vs YOLO

The framework supports inference using the default YOLO weights, or can use the NCNN format, which is optimised for different processing architecture. e.g. on a laptop without GPU acceleration the system runs faster with YOLO (30 FPS with 1280x720 px video, vs 24 FPS with NCNN), while an RPi5 runs much faster with NCNN (11 FPS with 640x480 px video, vs 3 FPS with YOLO). You can easily test which is faster by ticking or unticking the 'use NCNN' in the project settings.