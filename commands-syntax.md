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
raw_input() accepts a string, prints it, and then waits for the user to type something and press Enter 

name = raw_input("what is your name?")

# functions
defining a function:
def function_name(parameters):
   body

calling function:
function_name(parameters)



