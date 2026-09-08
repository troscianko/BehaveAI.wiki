
<img width="400" height="69" alt="BehaveAI_400" src="https://github.com/user-attachments/assets/6fb5cd16-d266-4e8b-9513-1734a45813bf" />


## A framework for detecting, classifying and tracking moving objects

BehaveAI is a user-friendly tool that identifies and classifies animals and other objects in video footage from their movement as well as their static appearance. The framework converts motion information into false colours that allow both the human annotator and convolutional neural network (CNN) to easily identify patterns of movement. The framework integrates both motion streams and static streams in a similar fashion to the mammalian visual system, separating the tasks of detection and classification.

The framework also supports hierarchical models (e.g. detect something from it's movement, then work out what exactly it is from conventional static appearance, or vice-versa); and semi-supervised annotation, allowing the annotator to rapidly correct errors made by initial models, making for a more efficient and effective training process.

![BehaveAI_flies](https://github.com/user-attachments/assets/99ae83fb-c001-4d5a-8338-0607a914d0c4)


#### Key features:
- Identifies objects and their behaviour based on motion and/or static appearance
- Fast user-friendly annotation - in under an hour you can create a powerful tracking model
- Identifies small (2 px!), fast moving, and motion-blurred targets
- Can track any type(s) of animal/object
- Tracks multiple individuals, classifying the behaviour of each independently
- Supports oriented bounding boxes and can track the orientation of objects/animals
- Semi-supervised annotation allows you to learn where the models are weak and focus on improving performance
- Tools for inspecting and editing the annotation library
- Live (edge) support - record videos, train, then run live video processing using the user interface
- Built around the versatile [YOLO](https://github.com/ultralytics/ultralytics) (You Only Look Once) architecture
- Computationally efficient - runs fine on low-end devices without GPUs
- Intuitive user interface with installers for Windows and Linux (including Raspberry Pi) and full user-interface
- Free & open source ([GNU Afferro General Public License](https://github.com/troscianko/BehaveAI/blob/main/LICENSE))


## Paper & Citation:
[PLOS Biology publication](https://doi.org/10.1371/journal.pbio.3003632)

If you use BehaveAI please cite:

* Troscianko, Jolyon, Thomas A. O’Shea-Wheller, James A. M. Galloway, and Kevin J. Gaston. (2026) 'BehaveAI Enables Rapid Detection and Classification of Objects and Behavior from Motion’. _PLOS Biology_ 24, no. 2 (2026): e3003632. https://doi.org/10.1371/journal.pbio.3003632.


## Video Guide (v1.2):
[<img width="350" alt="Screenshot from 2025-11-04 17-38-49" src="https://github.com/user-attachments/assets/5d76855e-d24f-4107-a6b9-c13aa98e6f79" />](https://www.youtube.com/watch?v=atEL14nxz9s)


## Workflow

<img width="900" src="https://github.com/user-attachments/assets/5260ba9f-0392-4d1a-9bb5-0daa8ffbf654" />

_Overview of the BehaveAI pipeline_

Combining the above steps, you can build an efficient workflow for your desired pipeline consisting of manual annotation, training, semi-automated annotation, retraining, and deployment. This process can be repeated as many times as needed with additional video data to deliver a sufficiently accurate model with minimal manual input. Below is a brief example of this when classifying behaviour in ants.

<img width="900" src="https://github.com/troscianko/BehaveAI/blob/Toshea111-patch-1/Ant%20Cleaning%20Example.gif" />

_Use the GUI to determine how best to use the static and motion streams for annotation_

<img width="900" src="https://github.com/troscianko/BehaveAI/blob/Toshea111-patch-1/Annotation%20Example.gif" />

_Annotate individuals with the desired behavioural classifiers, switching between static an motion streams as needed_

<img width="900" src="https://github.com/troscianko/BehaveAI/blob/Toshea111-patch-1/Annotation%20Example%201.gif" />

_Following training of an initial model, check predictions via auto-annotation and correct where required_

<img width="900" src="https://github.com/troscianko/BehaveAI/blob/Toshea111-patch-1/Deployment%20Example.gif" />

_Once satisfactory performance is achieved, run inference on videos to extract and visualise behavioural metrics_
