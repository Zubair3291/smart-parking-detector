# smart-parking-detector
Detecting free and occupied parking spots with one camera and a lightweight CNN
## Phase 1: Data exploration
- Dataset: CNR-EXT, 144,965 images of 164 parking slots over 23 days
- Classes: 79,307 busy, 65,658 free
- Baseline accuracy (always "busy"): 54.7%
- Split: by day, so the same parked car on the same day is not in both training and test
- Hard cases: dark and blurry images, spots hidden by bushes, tree shadows