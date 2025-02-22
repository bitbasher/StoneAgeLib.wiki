# string_to_numbers(string)
When the OpenSCAD Customizer is used and the user can enter a list of numbers, then the separator between the numbers can be spaces or comma's or something else or a combination of those.
This function retrieves the numbers from that string. At this moment only positive whole integer numbers can be used.
A list with numbers is returned.
# ShuffleList(list)
The ShuffleList function returns the list and with all the elements shuffled in a random way.
vector_add_2D(v)

This function adds vectors together. Each element is the addition of all the previous elements.
Suppose that there are many separate vectors and a list of points of all the vectors together has to be drawn.
# ReverseList(list)
The input list is returned in reverse order.
# RotateList(list,angle)
The OpenSCAD function rotate() rotates a shape, but sometimes that shape is created with coordinates in a list. The function RotateList() rotates a 2D shape around (0,0).
# TranslateList(list,point)
The OpenSCAD function translate() moves a shape, but sometimes that shape is created with coordinates in a list. The function TranslateList() moves a 2D shape with the 2D point. The point is a 2D coordinate as in [5,3].