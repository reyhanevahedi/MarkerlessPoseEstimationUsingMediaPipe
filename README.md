# MarkerlessPoseEstimation_MedPipe-based

# Markerless Lower-Limb Movement Analysis Using MediaPipe

## Project Overview

This project demonstrates a markerless approach to analysing human lower-limb movement using computer vision. A side-view video of repeated sit-to-stand movements was processed using **MediaPipe Pose Landmarker**, with **Python, OpenCV, NumPy, Pandas and Matplotlib** used for video processing, data extraction and visualisation.

## Methodology

The project involved the following steps:

1. **Video preprocessing:** Cropped the original video to focus on the participant and remove the surrounding black borders.
2. **Pose estimation:** Applied MediaPipe Pose Landmarker to the video to detect **33 body landmarks per frame**, extracting their normalised coordinates and visibility and presence scores.
3. **Landmark assessment:** Examined landmark visibility across the video. The side-view recording resulted in substantial occlusion of the far-side joints, so the subsequent kinematic analysis focused on the visible left side of the body.
4. **Kinematic feature extraction:** Converted the selected landmarks' normalised coordinates into pixel coordinates and calculated **2D projected hip and knee angles** using vector-based geometric calculations.
5. **Visualisation:** Generated **joint-angle trajectories**, **spatial landmark trajectories** and an **annotated video** displaying the detected lower-limb skeleton and corresponding joint angles over time.

## Results and Visualisations

The joint-angle trajectories capture approximately **three sit-to-stand repetitions**. The knee angle varies from approximately 90° in the seated position to around 175° in the standing position. The hip-angle trajectory also reflects changes in trunk inclination and posture throughout the movements.

**Figure 1 – Hip and knee joint-angle trajectories**

![Joint angle trajectories](outputs/figures/joint_angles.png)

The spatial landmark trajectories illustrate how the selected body landmarks move throughout the recording. The shoulder, hip, knee and ankle coordinates provide a complementary representation of the movement, showing the changes in their positions over time.

**Figure 2 – Spatial trajectories of selected left-side landmarks**

![Landmark trajectories](outputs/figures/landmark_trajectories.png)

**An annotated video** was also generated, overlaying the detected shoulder–hip–knee–ankle connections and joint markers, alongside the calculated hip and knee angles.

[View the annotated video](outputs/Sit_to_Stand_annotated.mp4)

## Limitations

This demonstration uses a single side-view recording and is intended as a basic computer-vision and kinematic-analysis exercise. The calculated angles are **2D projected angles**, rather than full three-dimensional anatomical joint angles. Analysis was restricted to the visible left side because of occlusion of the far-side landmarks. The project does not attempt to classify falls or establish clinical measures of fall risk.

## Further Details

The accompanying Jupyter notebook (`main.ipynb`) provides the **full implementation, step-by-step methodology, calculations, visualisation procedures and relevant technical considerations**.