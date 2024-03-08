# Attributes

Attributes are parts of elements that can modify how they look or work.

Attributes are put in the `att: {}` section when creating an element after the `type` and `def`.

### Example

`{type: "line", def: [[0,0],[1,5]], att: {strokeColor: "blue"}}`

* changes the stroke color to blue

## anchor

Anchors an element to another element so that it is moved with the other element. Takes a string with a composed element.

## dash

Makes the line a dashed line. Takes a number as a parameter.

* 0 for a solid line
* 1 for a dotted line
* 2 for a line with small dashes
* 3 for a line with medium dashes
* 4 for a line with big dashes
* 5 for a line with alternating medium and big dashes and large gaps
* 6 for a line with alternating medium and big dashes and small gaps

## fillColor

Changes the color of the fill. Takes a string which can be a hex code or color name.

## label

Creates a label that is attached to the element.

## name

Gives a name to the element and the name is displayed by the label. Takes a string.

## strokeColor

Changes the colors of strokes which are line on the element. Takes a string which can be a hex code or color name.

## strokeWidth

Changes the with of the stroke. Takes a number as a value.

## withLabel

Enables the label to be viewed. Takes a boolean true or false value.

## visible

Allows you to hide an element. Takes a boolean true or false value.