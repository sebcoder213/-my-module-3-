# -my-module-3-
I made a class, in my code, named Octopus, which illustrates various concepts learned in the course of Module 3: fields, readonly fields, constants and constructors.

I have created a read only field (Name) in order to ensure that when an Octopus object is created, the name cannot be modified. This contributes to the immutability of the object.

I inserted a regular field (Age) which may be updated as soon as it is created to show the old age of the octopus.

I took a constant (Eyes) and a statical read-only field (legs) to present the values that are universally constant to all octopuses. The constants are subjected to compilation into the code whereas the static read-only fields are computed at the runtime.

Last but not the least, I have included a constructor which assigns a Name and an expression bodied method (Describe) which prints the details of the octopus.

I selected this design as it illustrates the distinction between mutable and immutable members and how constructors and fields may interact to increase the ease of creation and safety of use in objects.
