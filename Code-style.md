Code style for Bubba3D
======================

C++:
----
### General
* Keep all lines shorter than 100 characters.

### Class definitions
How to handle constructors with many parameters:
```cpp
SomeLongClassName::SomeLongClassName(int argument1, int argument2, float argument3,
                                     float argument4, float argument5)
                                   : member1(argument1), member2(argument2)
{
    member3 = (argument3 + argument4) * argument5;
}
```