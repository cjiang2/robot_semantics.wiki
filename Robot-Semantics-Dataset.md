## Introduction

Our Robot Semantics Dataset consists of 720p 30fps RGB-D videos, where each of the video demonstrates a complete record over a special manipulation task such as "pouring water to the cup". The collection is done with an Intel RealSense D435i Camera.

### Previews for Human Videos
![](https://github.com/zonetrooper32/robot_semantics/blob/disc-v2c_with_KG-region_att/images/rs_wiki/human_rgb.gif)
![](https://github.com/zonetrooper32/robot_semantics/blob/disc-v2c_with_KG-region_att/images/rs_wiki/human_d.gif)

There are 94 human videos - 42,681 images in total.

### Previews Barrett RobotArm Videos
![](https://github.com/zonetrooper32/robot_semantics/blob/disc-v2c_with_KG-region_att/images/rs_wiki/robot_rgb.gif)
![](https://github.com/zonetrooper32/robot_semantics/blob/disc-v2c_with_KG-region_att/images/rs_wiki/robot_d.gif)

There are  46 WAM robot videos - 69,368 images in total. 

## Download
We currently provide a compressed set of extracted image frames. All images are extracted directly from our recorded Intel RealSense bagfiles. Images are resized into 224 x 224. Download them [here](coming_soon).

We also provide 43 [waypoint trajectories](https://1drv.ms/u/s!AlPXmYPNRMsudziRQFmOkrr7rsQ?e=ECe3tq) and [ROS pose data](https://1drv.ms/u/s!AlPXmYPNRMsueFzTL8fpsu1J3ss?e=xD1ISF) directly from our Barrett RobotArm. 

## Note
Please cite our work should you find our dataset helpful for your research:
```
@article{jiang2020understanding,
  title={Understanding Contexts Inside Robot and Human Manipulation Tasks through a Vision-Language Model and Ontology System in a Video Stream},
  author={Jiang, Chen and Dehghan, Masood and Jagersand, Martin},
  journal={arXiv preprint arXiv:2003.01163},
  year={2020}
}
```