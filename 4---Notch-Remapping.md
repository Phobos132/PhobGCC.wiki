Notch remapping is done by dividing stick space into triangular shaped regions, then applying an affine transformation(https://brilliant.org/wiki/affine-transformations/) to each triangular shaped region to match up the corners of each region with the desired notches:

![Remap](https://www.dropbox.com/s/mvht6oi6agl4bzm/Affine%20Transform.png?raw=1)

Region A gets transformed into region A', B into B', etc. This illustration is exaggerated to show how things work, the actual notch positions are not this far off. In this way things can be stretched so that when the stick is in the physical notch, it gives the correct coordinates.

This would be good enough for most purposes, but by itself this remapping will not allow for consistent 1.0 cardinals, the stick position in the notch is just not consistent enough. To address this I've added 'snap regions' where if you are close enough to the correct angle, the stick will snap to that angle:

![Notch Snap](https://www.dropbox.com/s/0a0ne5ob0pn9vs7/Snap%20Regions.png?raw=1)

I found that a region +/- 1 degree makes the notches consistent without really being noticeable otherwise. This behavior is easy to remove if the community decides it should not be allowed.