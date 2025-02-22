## Random Non Overlap
RandomNonOverlap(n,area,dist)
 href="https://github.com/Stone-Age-Sculptor/StoneAgeLib/wiki/Strings-and-lists#randomnonoverlapnareadist"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><p>This function creates a list of random points and all the points have a minimal distance to each other.</p>

Parameter | Description
-- | --
n | The number of points. The resulting number will be less, because all the points that are too close will be discarded.
area | The area to create the points in.
dist | The minimal distance between points.


<p>This function can be used for a birthday card to create shapes that 
do not overlap. The shapes could be hearts or stars or balloons.</p>
<p>Example: <a href="https://github.com/Stone-Age-Sculptor/StoneAgeLib/blob/main/examples/DemonstrationBirthdayCard.scad">DemonstrationBirthdayCard.scad</a></p>
<p>Result:</p>
<p><img src="https://private-user-images.githubusercontent.com/194648178/409546496-a4463e29-3bef-4abb-bb37-d3421d0fd9cc.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDAxODM0MjEsIm5iZiI6MTc0MDE4MzEyMSwicGF0aCI6Ii8xOTQ2NDgxNzgvNDA5NTQ2NDk2LWE0NDYzZTI5LTNiZWYtNGFiYi1iYjM3LWQzNDIxZDBmZDljYy5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwMjIyJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDIyMlQwMDEyMDFaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1jNWViZDdkZmFjMGFmMDEyMzEzMDJkNTU3NjJjMjg2YWExYmM2OWI4YzRkNDU5Y2JjMWZkYjRjZDE3NTJhNzU3JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.bIXidIoiQiQen01kem7rflpmixLrRSOV-aJOJJ5saBI" alt="wikiBirthdayCard" content-type-secured-asset="image/png"></p>
<p>It is a card with hearts, and the hearts do not overlap.<br>
The circles are there to show that they do not overlap, the circles are not in the final result.</p><!--EndFragment-->
</body>
</html>RandomNonOverlap(n,area,dist)

This function creates a list of random points and all the points have a minimal distance to each other.
Parameter 	Description
n 	The number of points. The resulting number will be less, because all the points that are too close will be discarded.
area 	The area to create the points in.
dist 	The minimal distance between points.

This function can be used for a birthday card to create shapes that do not overlap. The shapes could be hearts or stars or balloons.

Example: [DemonstrationBirthdayCard.scad](https://github.com/Stone-Age-Sculptor/StoneAgeLib/blob/main/examples/DemonstrationBirthdayCard.scad)

Result:

wikiBirthdayCard

It is a card with hearts, and the hearts do not overlap.
The circles are there to show that they do not overlap, the circles are not in the final result.