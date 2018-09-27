## Button Props

**custom** `object`
***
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

custom prop can have control over focus, hover, and active state of other props. by simply assiging an object to a key with the name of that state.

**active** `bool`
***
A Button can show that it is currently the active user selection

**disabled** `bool`
***
A button can show that it is currently unable to be interacted with

**basic** `bool`
***
A button can be rendered without a background

**primary** `bool`
***
A button can be formatted to show a primary state.