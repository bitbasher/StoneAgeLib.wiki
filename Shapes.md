# cylinder_fillet

cylinder_fillet(h,r=1,d,fillet,fillet_top,fillet_bottom,printable=false)

A cylinder with optional inward or outward fillet for the top and bottom.
The outward fillet is to connect it to a flat surface.

### Parameters:
*   h = the height
*   r = radius, default 1
*   d = diameter, can be used instead of radius
*   fillet = fillet for top and bottom.
*       A positive value for a outward fillet 
*       and a negative value for a inward fillet.
*   fillet_top = fillet for the top, overrides 'fillet'.
*   fillet_bottom = fillet for the bottom, overrides 'fillet'.

Note: There is no check on the size of the inward fillet.

To do:
1. Allow any angle for the optional chamfer at the bottom.

# module cylinder_fillet

module cylinder_fillet(h,r=1,d,fillet,fillet_top,fillet_bottom,printable=false)

# heart2D

The lower part of the heart is a sine curve on its side.
The upper part consists of two circle.

Parameters:
  size   : The overall width of the heart.
  raise  : (T|f) Raise the area between the two top circles.
  stretch: Make the lower part longer.
  shift  : Offset the bottom tip sidewards.
  points : Total number of points for the shape.

### To do
1. add a variable to make the tip at the bottom less pointy.

module heart2D(size=10,raise=0.1,stretch=0.1,shift=0,points=50)
{
Since the shape is made in four parts,
the number of points is divided by 4.
It is allowed that "n1" is not a whole number,
since the for-loop does not iterate with whole numbers.
  n1 = points / 4;

  c1 = 2*sqrt(2) + stretch;

Extra radius for the circles at the top.
It can not be a negative number.
When the "raise" and "stretch" are the same number,
then the "raise" should be half the value of "stretch"
for a match for the shape.
  e1 = raise < 0 ? 0 : raise / 2; 

The angle for the circles at the top are normally from 0 to 180.
However, if the middle between the circles is raised, 
then less than 180 degrees is used.