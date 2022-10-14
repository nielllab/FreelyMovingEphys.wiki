# Training networks

## Eyecam DLC network
Our code for eye tracking requires eight points to be labeled around the eye. You should plan to label this many, but fewer can work. Five points around the eye is the minimum needed to fit an ellipse, but a single point missing from a frame will eliminate that time point, so it's better to just use eight.

The analysis all works (and tracking performs well) without labeling the reflection of the IR light on the animal's pupil. It can help to stabilize the tracked positions if the camera arm moves relative to the eye (which should be a fixed vector if the camera is not bumped or loose). You can not use the points in the analysis, even if they are labeled. You should label

What you name the points does not matter and is not read in or reference at any point. The order that points are labeled in is important.

1. Eight points along the edge of the pupil (order does not matter, but they should be evenly spaced along the perimeter).
2. Inner, then outer corner of the eye (optional, but note it in the cfg.yml file).
3. Four points along the perimeter of the IR reflection (optional, but note it in the cfg.yml file).
4. Center-point of the IR reflection (optional, but note it in cfg.yml).

You can improve tracking quality significantly by *not* using rotation augmentation when training the network. Change the rotation option in the "pose_cfg.yaml" in the deeplabcut project prior to training.