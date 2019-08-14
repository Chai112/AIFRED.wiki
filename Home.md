###  By Chaidhat Chaimongkol, started on 5 May 2019
Written in C++ and GLSL. Currently attempts to detect and recognise faces and emotion.

### Goto [Mission & Goals](https://github.com/Chai112/AIFRED/wiki/Overview-&-Goals)
### Goto [Technical Documentation & My Thought processes](https://github.com/Chai112/AIFRED/wiki/Docs-&-Logs)
### Goto [Usage Instructions](https://github.com/Chai112/AIFRED/wiki/Usage-Instructions)
# Summary of Tasks
## Facial Detection   🌲==🧔🏽?
	
Currently almost finished.\
Uses [Viola-Jones' paper](https://www.cs.cmu.edu/~efros/courses/LBMV07/Papers/viola-cvpr-01.pdf) as the main concept. Can create Haar Features for accurate object detection.
	
## Facial Recognition & Verification   👱🏼‍♀️== 🧔🏽?
	
Currently being worked on.\
Uses [Facebook's Deepface paper](https://www.cs.toronto.edu/~ranzato/publications/taigman_cvpr14.pdf) as inspiration.\
2D fiducial landmarking points given by [OpenFace](https://github.com/TadasBaltrusaitis/OpenFace) (required external software).\
Facial alignment & representation & verification is done with my software using GLSL programming to take advantage of GPU processing.\
Uses Deep Learning and Convolutional Neural Networks for representation.
	
## Facial Identification 👱🏼‍♀️== {👩🏻,🧔🏽,👱🏼‍♀️}?

Currently not finished.\
Identification is done by repeatedly verifying faces.\
\
My program's workflow: detect, align, ~~represent, classify~~, verification, identification.\
(strikethrough was Facebook's Deepface method, for higher accuracy although more difficult to implement)
	
## Facial Emotion Recognition

Using OpenFace’s action units (similar to the aforementioned Haar face classifiers), emotion can be extrapolated from a face. This is not computed by my program but by OpenFace and is not my work.

### Goto [Technical Documentation & my thoughts logs](https://github.com/Chai112/AIFRED/wiki/Docs-&-Logs) for more indepth writing by me

**libraries & software required -**
* GLFW
* GLEW
* libPNG
* [OpenFace](https://github.com/TadasBaltrusaitis/OpenFace)