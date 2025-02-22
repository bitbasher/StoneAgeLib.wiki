# string_to_numbers(string)
When the OpenSCAD Customizer is used and the user can enter a list of numbers, then the separator between the numbers can be spaces or comma's or something else or a combination of those.
This function retrieves the numbers from that string. At this moment only positive whole integer numbers can be used.
A list with numbers is returned.
# ShuffleList(list)
The ShuffleList function returns a list with the elements of the input list randomly shuffled.
# vector_add_2D(v)
This function adds vectors together.
Each element is the addition of all the previous elements.
Suppose that there are many separate vectors and a list of points of all the vectors together has to be drawn.
# ReverseList(list)
The function returns a list with the elements of the input list in reverse order.
# RotateList(list,angle)
The function RotateList() rotates a 2D shape around (0,0).
This is the same operation as the OpenSCAD rotate() function, but taking the shape as a list of points.
# TranslateList(list,point)
The function returns a list representing a 2D shape rotated around "point".  
This is the same operation as the OpenSCAD translate() function, but taking the input shape as a list of points.