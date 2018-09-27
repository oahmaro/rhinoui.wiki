A Button indicates a possible user action.

# Button Props

## children `node`
Anything that can be rendered: numbers, strings, elements or an array can be passed to this prop.

## custom `object`
Pass custom styling to other props, in order to change their default CSS.
works on the following props:
* active
* disabled
* basic
* primary
* secondary
* success
* warning
* error
* color

the custom prop can have control over focus, hover, and active state of other props. by simply assigning an object to a key with the name of that state.

## active `bool`
A Button can show that it is currently the active user selection

## disabled `bool`
A button can show that it is currently unable to be interacted with

## basic `bool`
A button can be rendered without a background

## primary `bool`
A button can be formatted to show a primary state.

## secondary `bool`
A button can be formatted to show a secondary state.

## circular `bool`
A button can be circular.

## success `bool`
A button can be formatted to show a success state.

## warning `bool`
A button can be formatted to show a warning state.

## error `bool`
A button can be formatted to show an error state.

## color `string`
A button can have different predefined colors.
Enums: `red` `orange` `yellow` `olive` `green` `teal` `blue` `purple` `pink` `brown` `grey`

Or you can pass a normal CSS color value.