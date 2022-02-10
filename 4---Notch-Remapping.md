Notch remapping is done by dividing stick space into triangular shaped regions, then applying an affine transformation(https://brilliant.org/wiki/affine-transformations/) to each triangular shaped region to match up the corners of each region with the desired notches:

![Remap](https://www.dropbox.com/s/mvht6oi6agl4bzm/Affine%20Transform.png?raw=1)

Region A gets transformed into region A', B into B', etc. This illustration is exaggerated to show how things work, the actual notch positions are not this far off. In this way things can be stretched so that when the stick is in the physical notch, it gives the correct coordinates.