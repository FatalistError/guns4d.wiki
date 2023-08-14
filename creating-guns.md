## Creating a gun:
gun creation is mostly simple. Call `guns4d:inherit(gun definition)` this places your gun in a new table, it also returns a Instantiatable_class- this can be inherited with the same functions, allowing you to use templates. Do not instantiate it (class:new()), as this is only designed to be used in a controlled environment, and will likely crash or cause unexpected problems.

## Gun Definition
the definition of the gun is complex below the surface, so it's important that you don't add any unwanted variables within this table unless you really know what you're doing.

The variables in the table you may want to modify are as follows:

`name`name is the string that this gun goes by, it also will be used in the entity, so must follow minetest's naming procedures.\
`itemstring` itemstring is the string of the item that you must be holding to use the gun. The gun item.\
`properties` properties is the table containing the true "definition" of the gun, see [documentation here](https://github.com/FatalError42O/guns4d/wiki/properties).\
`consts` consts is for "constants", it's a list of read-only variables for various applications. It can be ignored safely.


