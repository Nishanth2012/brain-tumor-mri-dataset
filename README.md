# Brain Tumor MRI Dataset

MRI brain scans annotated for tumor detection. I collected the images online and annotated them myself in Roboflow, drawing bounding boxes around the tumors, then exported everything in YOLOv8 format.

- 637 images in total
- 453 train, 127 validation, 57 test
- One class: Brain Tumor
- Format: YOLOv8 (each image has a matching `.txt` label file)
- License: CC BY 4.0

## Structure

```
train/images  train/labels
valid/images  valid/labels
test/images   test/labels
data.yaml
```

`data.yaml` has the folder paths and the class name, so you can point a YOLOv8 training config straight at it.

## How to use it

To train a YOLOv8 model on it, point the data argument at `data.yaml`:

```
yolo task=detect mode=train model=yolov8s.pt data=data.yaml epochs=30 imgsz=640
```

If you just want the raw labels, each `.txt` file holds the class id and the bounding box in normalised YOLO format (`class x_center y_center width height`).

## Where it is used

I put this together for my brain tumor detection project, where I trained a YOLOv8 model on it. The code and results are here: https://github.com/Nishanth2012/Brain-Tumor-Classification-using-Yolov8
