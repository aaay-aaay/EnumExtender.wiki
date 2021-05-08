When an enum is extended:
* Existing enum values will stay and have the same values. This is required because references to them in compiled code actually just end up being integers, so changing their values would break literally anything that uses them.
* When a new value is added, it is added with the smallest positive value that is not already being used. If all positive values are in use, the behaviour is undefined.
* If a name that is added is already in use, the behaviour is also undefined.
* All methods in `Enum` will behave as if the enum has been replaced with a version extended according to the above rules.

# Implementation details
:warning: **The behaviour described in this section is not guaranteed to be constant. Do not rely on EnumExtender's behaviour being exactly this.**

In EnumExtender's `OnLoad`, a dynamic assembly named `EnumExtender_Generated` is created. When extending enums, new enums are created in this assembly, and all of the necessary values are copied into it.

To make methods in `Enum` behave, they are all hooked to convert between the original enum types and the extended enum types, so that the original code receives and operates on the extended type, but anything it returns involving the extended type is converted back to the original type.