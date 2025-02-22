## [Random Non Overlap](https://github.com/Stone-Age-Sculptor/StoneAgeLib/wiki/Strings-and-lists#randomnonoverlapnareadist)(n,area,dist)

This function returns "number" of points inside a given "area" as a list.
Each point is guaranteed to be at least "dist" units from any other.

Parameter | Description
-- | --
n | The number of points to generate
area | The area points must be in.
dist | The minimum distance between points.

The function operates by generating all "n" points in the "area", then checking each point for any other points within the minimum distance of it.
Offending points are deleted from the list.
This means that the number of points in the list will be less than "n".

The positions of the points are not tested against the boundaries of the area.

## Example
This function can be used to decorate a birthday card with non-overlapping shapes like hearts

[DemonstrationBirthdayCard.scad](https://github.com/Stone-Age-Sculptor/StoneAgeLib/blob/main/examples/DemonstrationBirthdayCard.scad)

Result:

![wikiBirthdayCard](https://private-user-images.githubusercontent.com/194648178/409546496-a4463e29-3bef-4abb-bb37-d3421d0fd9cc.png)

The circles show the minimum distance around each point.
