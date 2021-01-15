## Introduction

Our Robot Semantics Dataset consists of 720p 30fps RGB-D videos, where each of the video demonstrates a complete record over a special manipulation task such as "pouring water to the cup". The collection is done with an Intel RealSense D435i Camera.

### Previews for Human Videos
![](https://github.com/zonetrooper32/robot_semantics/blob/main/images/rs_wiki/human_rgb.gif)
![](https://github.com/zonetrooper32/robot_semantics/blob/main/images/rs_wiki/human_d.gif)

There are 94 human videos - 42,681 images in total.

### Previews for Barrett RobotArm Videos
![](https://github.com/zonetrooper32/robot_semantics/blob/main/images/rs_wiki/robot_rgb.gif)
![](https://github.com/zonetrooper32/robot_semantics/blob/main/images/rs_wiki/robot_d.gif)

There are 46 WAM robot videos - 69,368 images in total. 

## Download
We currently provide a compressed set of extracted image frames. All images are extracted directly from our recorded Intel RealSense bagfiles. Download list **(Make sure you have enough storage!)**:

- **Raw 720p uncompressed rsbag files:** [Here](https://drive.google.com/drive/folders/1aU5ie7HRhuSKQuz43kF1FlFX4--JSIkc?usp=sharing)

- **Annotations:** [Here](https://drive.google.com/drive/folders/1aZJ64u7PvJJR-7JV9QbNrs6cn2y7LTFD?usp=sharing)

Use [bag2image script](https://github.com/zonetrooper32/robot_semantics/blob/main/datasets/bag2image.py) to extract raw RGB and depth frames from the bagfiles. Make sure you have pyrealsense2 installed.

Additionally, we provided **pre-extracted and downsized (224*224) dataset**: [Here](https://drive.google.com/file/d/123DJbYEDsdmRS7VIv22WE51RokKLjybG/view?usp=sharing)

1 types of annotations are available: 
- Command: Similarly structured as described w/ some word tokens updated, compared to paper version. 

We also provide 43 [waypoint trajectories](https://1drv.ms/u/s!AlPXmYPNRMsudziRQFmOkrr7rsQ?e=ECe3tq) and [ROS pose data](https://1drv.ms/u/s!AlPXmYPNRMsueFzTL8fpsu1J3ss?e=xD1ISF) directly from our Barrett RobotArm. 

## Note
To compare your model performance against the ones in the paper, refer to [Benchmark](https://github.com/zonetrooper32/robot_semantics/wiki/Benchmarks-for-Robot-Semantics-Dataset) page.

Please cite our work should you find our dataset helpful for your research:
```
@article{jiang2020understanding,
  title={Understanding Contexts Inside Robot and Human Manipulation Tasks through a Vision-Language Model and Ontology System in a Video Stream},
  author={Jiang, Chen and Dehghan, Masood and Jagersand, Martin},
  journal={arXiv preprint arXiv:2003.01163},
  year={2020}
}
```