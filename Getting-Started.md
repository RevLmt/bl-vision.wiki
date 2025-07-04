# Getting Started

This page covers the basics of the N-panel where the Bl Vision add-on is located. To toggle access **press N**.


## N-Panel Overview
The N-Panel for Bl Vision is separated into 3 sections:
1. Item registration
2. Ray Cast
3. Save Panel

![Bl-Vision-N-Panel-annotated-jpg](https://github.com/user-attachments/assets/687009ea-e024-48bc-9753-1ba34366024b)

### 1. Item Registration

This section is where you register Objects, Collections, or Particle Emitters. Registered items will be tracked for annotations.


### 2. Ray Cast

This section enables or disables ray casting for occlusion detection. Occlusion is when an object blocks the target object, either partially or fully.

### 3. Save Panel

This section enables and disables automatic annotations upon rendering. It also allows you to choose the format for annotations.

Right now, bounding boxes are only supported. So, if the Bounding Box item is checked, annotations will be generated at the root folder for any render. During testing or during normal Blender usage, it is helpful to keep this unchecked. Otherwise, annotations will always be generated upon pressing F12 or Ctrl-F12 (Cmd-F12 for Mac).

Root folder specifies the parent directory where both images and annotations will be output. When you change this root path, the render path changes as well. So, keep in mind when using Blender under normal usage (without collecting annotations).
 