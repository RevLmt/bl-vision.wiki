# Getting Started

This page covers the basics of the N-panel where the Bl Vision add-on is located. To toggle access **press N**.


## N-Panel Overview
The N-Panel for Bl Vision is separated into 3 sections:
1. **Item registration (Red)**
2. **Ray Cast (Green)**
3. **Save Panel (Blue)**

![Bl-Vision-N-Panel-annotated-jpg](https://github.com/user-attachments/assets/687009ea-e024-48bc-9753-1ba34366024b)

### 1. Item Registration
This section is where you register Objects, Collections, or Particle Emitters. Registered items will be tracked for annotations.

<img width="399" alt="N-Panel-Selection" src="https://github.com/user-attachments/assets/47810dd1-c356-4415-ad48-203ef43dd85a" />

There are 3 Modes: Object, Collection, and Particle Emitter

**Object Mode** allows you to select individual objects. The name of the object is used for the class name during annotation.

At the moment, this only supports individual objects. So, if you plan to draw a single bounding box around multiple objects, either combine the meshes into one object or use the Collection Mode.

Object mode allows for instancing. This can be toggled with "Use Instance" for every object listed. This allows for usage of geometry nodes to create instances or arrays of objects, while referencing a single mesh. This is very memory efficient compared to copying the object directly.

**Collection Mode** allows for whole collections to be annotated. The name of the collection is used for the class name during annotation. This allows for grouping objects under a single class or category.

**Particle Emitter** allows for tracking objects that are rendered via the particle system. Select and object that has a particle system setup. The name of the object rendered is used for the class name during annotation. Collections rendering is not supported at this moment.

The buttons _Add_ and _Remove_ control what items are registered to the list. If you select an object, collection, or an object that serves as a particle emitter. You can select list items and press _Remove_ in order to remove them from the list.

_Category ID_ is the class ID that will be used for annotations. This can be automatically set in numerical order by pressing the _Auto Assign Categories_ button. This will assign numbers numerically starting at 1.

_Test Bounding Boxes_ button allows for you to see what bounding boxes were found in the _current frame_ by the _active camera_. This is more useful for testing Ray Casting methods. So, it will be detailed more in that section.

### 2. Ray Cast

This section enables or disables ray casting for occlusion detection. Occlusion is when an object blocks the target object, either partially or fully. If this is not selected all objects in the view direction of the active camera will be labeled, whether or not they are blocked by other objects.

<img width="388" alt="N-Panel-Raycast" src="https://github.com/user-attachments/assets/4d7c634f-1ba8-457e-8773-e10cb81042d1" />

There exist two (2) methods currently for Ray Cast:
1. Origin (Fast)
2. Projected Mesh (Accurate)

#### Origin
A single ray is shot at the "origin" of your model. If the ray hits the object mesh, it will be counted as visible. If the ray hits another object first, your object will be considered occluded.

This is based on where you set the origin, which you'll need to be wary of (as it is easy to change in Blender). To set the origin back to the center of the geometry for an object: select the object in Object Mode, right-click, select Set Origin, and choose Origin to Geometry.

#### Projected Mesh
This method projects the mesh onto a single plane, that is perpendicular to your camera view. Rays are shot at every node on this projected mesh. The user chooses the proportion of the mesh that must be intersected. If that proportion is met, the object is counted as visible. If not, it is counted as occluded. 

Depending on how dense your mesh is, this can be a slow process. However, it works much better for complex-shaped objects and large objects (where the origin is not a good representation of object visibility). Large being relative to the camera's view of the object.

### 3. Save Panel

This section enables and disables automatic annotations upon rendering. It also allows you to choose the format for annotations.

<img width="388" alt="N-Panel-Save" src="https://github.com/user-attachments/assets/e2d8e2ed-b3b7-4762-8102-78d462c87666" />

Right now, bounding boxes are only supported. So, if the Bounding Box item is checked, annotations will be generated at the root folder for any render. During testing or during normal Blender usage, it is helpful to keep this unchecked. Otherwise, annotations will always be generated upon pressing F12 or Ctrl-F12 (Cmd-F12 for Mac).

Root folder specifies the parent directory where both images and annotations will be output. When you change this root path, the render path changes as well. So, keep in mind when using Blender under normal usage (without collecting annotations).
 