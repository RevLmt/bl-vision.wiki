Welcome to the bl-vision wiki! Be sure to check out the ![Getting Started](https://github.com/RevLmt/bl-vision/wiki/Getting-Started) section of the wiki to learn how to use the tool.

## Installation

To install the add-on in Blender:

1. **Download the latest Release as a ZIP file.**
2. Open Blender (version 4.2 or higher).
3. Go to **Edit > Preferences**.

![Blender Preferences Location](https://github.com/RevLmt/bl-vision/blob/75538dc6ca2cfa32e43944800d9d50c61ffd262c/images/Install_from_disk.png)

4. Select the **Add-ons** tab.
5. Click the **downward-facing arrow icon** in the upper right corner.
6. Choose **Install from Disk...** from the dropdown.

![Install from disk](https://github.com/RevLmt/bl-vision/blob/75538dc6ca2cfa32e43944800d9d50c61ffd262c/images/blender-preferences.png)

7. Select the downloaded ZIP file.
8. Enable the checkbox next to the add-on to activate it.

## Basic Usage

To view the N-Panel containing the primary Add-On functions, **press N** when the mouse is in the 3D Viewport. Or, press the sideways arrow at the upper right-hand corner of the viewport.

For a video walkthrough, check out [BL-Vision Walkthrough](https://youtu.be/RpkObzZebEw?si=HOy2GaxOPvOS5cUb)
This video also shows a briefer overview on workflow: [Chaotic Scene Walkthrough](https://youtu.be/NmfPzO0wyBc?si=RwXNxVE2NTZ2v6Vw&t=199)

### General Workflow
The general workflow is from top-to-bottom on the UI. Specific steps are as follows:

1. Select a Mode: Object, Collection, or Particles
2. Add Objects, Collections, or Particle Emitters to the list.
   - Assign category ID's. These will be the class ID's referenced in your object detection training.
   - You can either assign these manually, or click the Auto Assign button to give ID's in ascending order.
      - Note: The auto-assignment starts at 1. If I get enough who users want to change this to 0, it will be changed to that.
3. Enable (or Disable) Raycast.
   - This allows for detecting blocked/occluded objects.
   - There are a couple of methods to choose from here.
4. Test Bounding Boxes for the given frame. Bounding boxes found will be displayed based on the view of the active camera for that animation frame.
4. Choose output format
5. Enable Bounding Boxes by checking the box.
   - This tells the system to record bounding box labels and the associated YAML or JSON file (depending upon if YOLO or COCO format is chosen.
   - This will cause labels to be recorded every Render. **Note** this includes single frame renders (even if you don't save the image)
6. Choose the root folder to save both labels and images to.
   - If a standard format is chosen, a folder structure containing images and labels will be created for you, based on the data format chosen.
   - Alternatively, one can also choose specific folders for labels and images. **Note** I don't use this functionality much yet. So, if you find problems, please create a discussion or post an issue.


## Updating Add-On
Comes with an updater inside of the Blender GUI. Any new releases will be available there. No need to go to GitHub to download the latest release. 

To update:
1. Go to Preferences
2. Go to Add-Ons
3. Expand the tab for bl-vision
4. Click check for updates




