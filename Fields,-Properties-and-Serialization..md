This wiki page contains information on how to properly layout fields, properties, serialization and some useful tips of usage.

## Table of Contents

## Fields
The field, a pesky variable that without being done properly can lead to some very annoying circumstances later on.

### Naming Conventions
Heres the basics to always remember:
* Always use camelCase for fields.
* Always use PascalCase for properties.
* All private variables that have a property assigning to it, must be underscored.This also applies to editor exposed variables like public/serialized. Example: 
``private float _expensiveCalculation;
public ExpensiveCalcuation { 
get => return _expensiveCalculation; set => _expensiveCalculation = value; };
``
* Your variable names must have two words atleast, instead of *speed* in which is a float which is used to manipulate movement, you'd therefore make it *movementSpeed*, this also allows the reader to understand what the variable does aswell as find it much easier.
* Booleans are usually IF this, if that, like isJumping  isRunning, isShooo
### Private vs Public
Now, obviously you know the answer, if you want a variable to be accessed by another class you just make it private and make a get setter for it, but heres the problem, when are you meant to make it public, serialized, or use a get setter? Well in unity this is a very big question that doesnt exactly get explained thoroughly.

#### Public/Editor
There are three types of Public variable usage, ``being lazy`` - ``editor`` - ``accessability``.

Obviously we want to avoid the lazy usage but in some cases being lazy is perfectly fine and fits into the standard, for example if we have a variable that is constantly changing and constantly being read, with zero calculations its literally just a variable then by all means make it public and go ham (Examples of this include but not limited to: Arrays, Structs, Classes etc).

This sadly becomes terrible when its a variable thats got some form of calculation, checker, or is a read only value, ontop of that it will be exposed to the editor unless you add a ``[HideInInspector]`` before it, but we still want to avoid any uneccesary public data, so thats where *Properties* come in.

Now, if you want a value in the inspector but also accessable by everything then yes, make it public, like by all means this is perfect practice and is great accessability.

Now if you have a private variable but wish to expose it to the editor you can use ``[SerializeField]``.

### Layout

## Properties (Get/Setters)

## Serialization