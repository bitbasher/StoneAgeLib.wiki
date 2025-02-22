# string_to_numbers(string)
Returns a list of positive integers scanned from the input "string" disregarding all other characters.
When no numbers are found an empty list is returned.

Values for some preference settings are taken from the user as string of numbers with no restrictions on how the numbers are separated, if at all.
This function retrieves numbers from such strings by looking for groups of consecutive digits (0-9) _only_.
Specifically the dash, "-", and period, ".", are ignored so decimal fractions and negative numbers are not recognized.
Likewise characters that normally separate elements in a list are ignored.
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