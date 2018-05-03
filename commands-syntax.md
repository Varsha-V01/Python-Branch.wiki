#Type Casting:

int/float -> string
str(variable_name)

float/string -> integer   [if we convert a float number to integer it will round down]
int(variable_name)

#Accessing string by their index

name = Varsha
name_index_1 = name[0]
print name_index_1 

OUTPUT: V

---OR---

name_index_1 = Varsha[0]
print name_index_1 

OUTPUT: V

NOTE: same concept goes with most of functions supported by STRING. we can directly use function to string instead of assigning to a variable.

#using string functions example

parrot = "Norwegian Blue"

print parrot.lower()

NOTE: Methods that use dot notation like "lower" can be used only with string but others like str and len methods can be used with other data types.

#String formatting

string_1 = "Camelot"
string_2 = "place"

print "Let's not go to %s. 'Tis a silly %s." % (string_1, string_2)


# if conditions

if condition:
   body
elif condition:
   body
else:
   body

#input from console
input() 
raw_input() accepts a string, prints it, and then waits for the user to type something and press Enter 

name = raw_input("what is your name?")

# functions
defining a function:
def function_name(parameters):
   body

calling function:
function_name(parameters)

# modules:
A module is a file that contains definitions—including variables and functions—that we can use once it is imported.

import module_name

module_name.function_name()

Eg:

import math               from math import sqrt
print math.sqrt(25)       print sqrt(25)

in first example we are importing whole "math" module so we need to specify module name before using the function
in example 2 we are only importing sqrt function so we need not use module name to call the function.

If we want to uses all the variables and function from a module and do not want to keep typing module name before function or variable; we can import all the components.

from math import *

# the code will show you everything available in the math module 

import math # Imports the math module
everything = dir(math) # Sets everything to a list of things from math
print everything # Prints 'em all!
 
output:
['__doc__', '__name__', '__package__', 'acos', 'acosh', 'asin', 'asinh', 'atan', 'atan2', 'atanh', 'ceil', 'copysign', 'cos', 'cosh', 'degrees', 'e', 'erf', 'erfc', 'exp', 'expm1', 'fabs', 'factorial', 'floor', 'fmod', 'frexp', 'fsum', 'gamma', 'hypot', 'isinf', 'isnan', 'ldexp', 'lgamma', 'log', 'log10', 'log1p', 'modf', 'pi', 'pow', 'radians', 'sin', 'sinh', 'sqrt', 'tan', 'tanh', 'trunc']


# For loop

for number in range (start, end, step):
    print("The current number is ", number)

range is a function 
in is a keyword

To stop a loop or break away from it we can use break statement.
To skip the remaining portion of loop statements and continue with the next iteration, we can use continue statement.
Pass is a statement used to do nothing. On encountering pass, nothing will be executed and counter will move to the next applicable statement.


