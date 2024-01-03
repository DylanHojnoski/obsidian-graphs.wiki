Obsidian Graphs is controlled through using a code block with the "graph" language. It the takes YAML to create a graph and add elements to the graph. The underlying graphing library being used is JSXGraph so if there is something that you are looking for that is not in this documentation go to [JSXGraph Docs](https://jsxgraph.org/wp/docs/index.html). There are some features in the JSXGraph Docs that will not be possible with this plugin.

## Bounds

The bounds controls the initial size of the graph it is defined through four numbers in an array `[xmin, ymax, xmax, ymin]`

```
bounds: [-10, 10, -10, 10]
```
![20240103_13h51m19s_grim](https://github.com/DylanHojnoski/obsidian-graphs/assets/68570349/1c77dae1-b34f-4deb-9f3e-b953359c1a1f)

## Keep Aspect Ratio

`keepAspectRatio` when set to true makes it so that the scale of both axis will always be the same. This is good when graphing a circle and wanting it to actually appear like a circle.

```
bounds: [-10, 10, 10, -10]
keepAspectRatio: true
elements: [
	{type: "circle", def: [[0,0], 5]}
]
```

```graph
bounds: [-10, 10, 10, -10]
keepAspectRatio: true
elements: [
	{type: "circle", def: [[0,0], 5]}
]
```

## Navigation

At the bottom right of the graph there is navigation to move within the graph. By default navigation is on but can be disabled with `showNavigation: false`

* \+
	* zoom in
* O 
	* reset zoom and position
* \-
	* zoom out
* $\leftarrow$
	* move left
* $\downarrow$
	* move down
* $\uparrow$
	* move up
* $\rightarrow$
	* move right
	
With navigation

```
bounds: [-10, 10, 10, -10]
```

```graph
bounds: [-10, 10, 10, -10]
```

Without navigation

```
bounds: [-10, 10, 10, -10]
showNavigation: false
```

```graph
bounds: [-10, 10, 10, -10]
showNavigation: false
```

## Elements

### Creating Elements

To create elements you need to make an elements array `elements: []`. Within that array you can make any of the following type of elements.

There are three fields that need to be filled out 

1. Type
	* `"type: "name"`
	*  a string with the name of the element you are creating in all lower case and no spaces
2.  Definition 
	* `def: []`
	*  an array that contains the defining parameters of the element this can be a number, another element, an array of numbers, or a function
1. Attribute
	* `att: {}`
	* an object that contains attributes which modify features of elements
		* name
		* inverse
		* chartStyle
		* fillColor
		* strokeColor
		* fillOpacity
		
#### Creating Functions

To make a function as a parameter you need to make a string such as `"f:"` after the f: you can put any kind of math that you want. You can use one variable `x`. While `x` may not always represent the actual x-axis you must always use `x` as the variable

Math Operators
* \+
	* addition
* \-
	* subtraction
*  \*
	* multiplication
* \
	* division

For more complex math functions use the [Javascript math functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math)

Some examples:
* `Math.PI`
* `Math.abs()`
* `Math.exp()`
* `Math.sin()`
* `Math.cos()`
* `Math.pow()`

```
bounds: [-10, 10, 10, -10]
elements: [
	{type: "functiongraph", def: ["f:Math.sin(x)"]}
]
```

```graph
bounds: [-10, 10, 10, -10]
elements: [
	{type: "functiongraph", def: ["f:Math.sin(x)"]}
]
```

#### Composing Elements
Elements can be composed to make other elements if an elements takes a point or line as a parameter then you can give it an already existing one. The element given as a parameter has to be defined before where it is being used and is accessed by passing in the index number starting at 0 for the element as a string with an e before it `"e0"`.

For example a line requires two points to be created so we can create two points before the line and then pass in the points as parameters.

```
bounds: [-10,10,10,-10]
elements: [
	{type: "point", def: [1,1]},
	{type: "point", def: [4,5]},
	{type: "line", def: ["e0","e1"]}
]
```

```graph
bounds: [-10,10,10,-10]
elements: [
	{type: "point", def: [1,1]},
	{type: "point", def: [4,5]},
	{type: "line", def: ["e0","e1"]}
]
```

### Arrow 

Arrow creates an arrow on the graph it takes two points with the second point being where the arrow head is pointing

```
bounds: [-10, 10, 10, -10]
elements: [
	{type: "arrow", def: [[2,0], [-1,4]]}
]
```

```graph
bounds: [-10, 10, 10, -10]
elements: [
	{type: "arrow", def: [[2,0], [-1,4]]}
]
```

### Boxplot

Creates a boxplot which takes an array containing at least 5 quantiles and then a number for the axis position and a number for the width `[[quantiles], axis, width]`

```
bounds: [-10, 10, 10, -10]
keepAspectRatio: true
elements: [
	{type: "boxplot", def: [[-1, 2, 3, 3.5, 5], 2, 4]}
]
```

```graph
bounds: [-10, 10, 10, -10]
keepAspectRatio: true
elements: [
	{type: "boxplot", def: [[-1, 2, 3, 3.5, 5], 2, 4]}
]
```

### Chart

Chart creates different types of charts it takes in an array of data and in the att you need to set chartStyle which can be
* bar
* fit
* line
* pie
* points
* radar
* spline

#### Bar

```
bounds: [-10, 10, -10, 10]
elements: [
	{type: "chart", def: [1,2,3,4], att: {chartStyle: "bar"}}
]
```

```graph
bounds: [-10, 10, 10, -10]
elements: [
	{type: "chart", def: [1,2,3,4], att: {chartStyle: "bar"}}
]
```

#### Fit

```
bounds: [-10, 10, -10, 10]
elements: [
	{type: "chart", def: [1,2,3,4], att: {chartStyle: "fit"}}
]
```

```graph
bounds: [-10, 10, 10, -10]
elements: [
	{type: "chart", def: [1,2,3,4], att: {chartStyle: "fit"}}
]
```

#### Line

```
bounds: [-10, 10, -10, 10]
elements: [
	{type: "chart", def: [1,2,3,4], att: {chartStyle: "line"}}
]
```

```graph
bounds: [-10, 10, 10, -10]
elements: [
	{type: "chart", def: [1,2,3,4], att: {chartStyle: "line"}}
]
```

#### Pie

```
bounds: [-10, 10, -10, 10]
elements: [
	{type: "chart", def: [1,2,3,4], att: {chartStyle: "pie"}}
]
```

```graph
bounds: [-10, 10, 10, -10]
elements: [
	{type: "chart", def: [1,2,3,4], att: {chartStyle: "pie"}}
]
```

#### Points

```
bounds: [-10, 10, -10, 10]
elements: [
	{type: "chart", def: [1,2,3,4], att: {chartStyle: "points"}}
]
```

```graph
bounds: [-10, 10, 10, -10]
elements: [
	{type: "chart", def: [1,2,3,4], att: {chartStyle: "points"}}
]
```

#### Radar

Radar needs a paramArray

```
bounds: [-10, 10, -10, 10]
elements: [
	{type: "chart", def: [[1,2,3],[4,3,2],[-5, -6, 0],[-1,5,1]], att: {chartStyle: "radar", paramArray: ["x", "y", "z"]}}
]
```

```graph
bounds: [-10, 10, 10, -10]
elements: [
	{type: "chart", def: [[1,2,3],[4,3,2],[-5, -6, 0],[-1,5,1]], att: {chartStyle: "radar", paramArray: ["x", "y", "z"]}}
]
```

#### Spline

Takes an array of x coordinates and an array of y coordinates

```
bounds: [-10, 10, -10, 10]
elements: [
	{type: "chart", def: [[1,2,3],[4,3,2]], att: {chartStyle: "spline"}}
]
```

```graph
bounds: [-10, 10, 10, -10]
elements: [
	{type: "chart", def: [[1,2,3],[4,3,2]], att: {chartStyle: "spline"}}
]
```

### Circumcircle


Creates a circle that lies on three points. Takes three points as the parameters `[[x,y],[x,y],[x,y]]`

```
bounds: [-10, 10, 10, -10]
elements: [
	{type: "circumcircle", def: [[0,2], [2,1], [3,3]]}
]
```

```graph
bounds: [-10, 10, 10, -10]
elements: [
	{type: "circumcircle", def: [[0,2], [2,1], [3,3]]}
]
```

### Circle

Circle creates a circle at the given x,y point and then takes a radius

```
bounds: [-10, 10, 10, -10]
"keepAspectRation": true
elements: [
	{type: "circle", def: [[0, 0],3]}
]
```

```graph
bounds: [-10, 10, 10, -10]
keepAspectRatio: true
elements: [
	{type: "circle", def: [[0, 0],3]}
]
```

### Circumcenter

Creates a point at the midpoint of three points. Takes three points for the parameters `[[x,y],[x,y],[x,y]]`

```
bounds: [-10, 10, 10, -10]
elements: [
	{type: "circumcenter", def: [[0,2], [2,1], [3,3]]}
]
```

```graph
bounds: [-10, 10, 10, -10]
elements: [
	{type: "circumcenter", def: [[0,2], [2,1], [3,3]]}
]
```

### CircumcircleArc

Creates an arc that lies on three points. Takes three points as the parameters `[[x,y],[x,y],[x,y]]`

```
bounds: [-10, 10, 10, -10]
elements: [
	{type: "circumcirclearc", def: [[0,2], [2,1], [3,3]]}
]
```

```graph
bounds: [-10, 10, 10, -10]
elements: [
	{type: "circumcirclearc", def: [[0,2], [2,1], [3,3]]}
]
```

### Curve

Creates a curve which can make parametric curve, polar curves, or data plots. 

#### Parametric

The first parameter is a number or function that describes the x-coordinate. The second parameter is a number of function that describes the y-corrdinate. The third and fourth parameter are optional and define the left and right interval borders for the curve

```
bounds: [-10, 10, 10, -10]
keepAspectRatio: true
elements: [
	{type: "curve", def: ["f:x-Math.sin(x)", "f:1-Math.cos(x)", 0, "f:2*Math.PI"]}
]
```

```graph
bounds: [-10, 10, 10, -10]
keepAspectRatio: true
elements: [
	{type: "curve", def: ["f:x-Math.sin(x)", "f:1-Math.cos(x)", 0, "f:2*Math.PI"]}
]
```

#### Polar

The first parameter is a function in terms of phi (use x as variable). The second parameter is the offset of the curve and has to be an array containing numbers. The third and fourth parameters describe the left and right interval border

```
bounds: [-10, 10, 10, -10]
keepAspectRatio: true
elements: [
	{type: "curve", def: ["f:1-Math.cos(x)", [1,0], 0, "f:2*Math.PI"]}
]
```

```graph
bounds: [-10, 10, 10, -10]
keepAspectRatio: true
elements: [
	{type: "curve", def: ["f:1-Math.cos(x)", [1,0], 0, "f:2*Math.PI"]}
]
```

#### Data Plots

The first parameter is an array of the x values and the second parameter is an array of the y values.

```
bounds: [-10, 10, 10, -10]
keepAspectRatio: true
elements: [
	{type: "curve", def: [[0,1,2,3,4,5,6,7,8,9],[9.2,1.3,7.2,-1.2,4.0,5.3,0.2,6.5,1.1,0.0]]}
]
```

```graph
bounds: [-10, 10, 10, -10]
keepAspectRatio: true
elements: [
	{type: "curve", def: [[0,1,2,3,4,5,6,7,8,9],[9.2,1.3,7.2,-1.2,4.0,5.3,0.2,6.5,1.1,0.0]]}
]
```

### CurveDifference

Difference of two closed path elements. Takes two elements for parameters. You will also want to put a `fillColor` in the `att`.

```
bounds: [-10, 10, 10, -10]
keepAspectRatio: true
elements: [
	{type: "functiongraph", def: ["f:Math.cos(x)"]},
	{type: "inequality", def: ["e0"], att: {inverse:true, fillOpacity: 0.1}},
	{type: "circle", def: [[0,0],4]},
	{type: "curvedifference", def: ["e1", "e2"], att: {fillColor: "yellow", fillOpacity: 0.6}}
]
```

```graph
bounds: [-10, 10, 10, -10]
keepAspectRatio: true
elements: [
	{type: "functiongraph", def: ["f:Math.cos(x)"]},
	{type: "inequality", def: ["e0"], att: {inverse:true, fillOpacity: 0.1}},
	{type: "circle", def: [[0,0],4]},
	{type: "curvedifference", def: ["e1", "e2"], att: {fillColor: "yellow", fillOpacity: 0.6}}
]
```

### CurveIntersection

Intersection of two closed path elements. Takes two elements for parameters. You will also want to put a `fillColor` in the `att`.

```
bounds: [-10, 10, 10, -10]
keepAspectRatio: true
elements: [
	{type: "functiongraph", def: ["f:Math.cos(x)"]},
	{type: "inequality", def: ["e0"], att: {inverse:true, fillOpacity: 0.1}},
	{type: "circle", def: [[0,0],4]},
	{type: "curveintersection", def: ["e1", "e2"], att: {fillColor: "yellow", fillOpacity: 0.6}}
]
```


```graph
bounds: [-10, 10, 10, -10]
keepAspectRatio: true
elements: [
	{type: "functiongraph", def: ["f:Math.cos(x)"]},
	{type: "inequality", def: ["e0"], att: {inverse:true, fillOpacity: 0.1}},
	{type: "circle", def: [[0,0],4]},
	{type: "curveintersection", def: ["e1", "e2"], att: {fillColor: "yellow", fillOpacity: 0.6}}
]
```

### CurveUnion

Union of two closed path elements. Takes two elements for parameters. You will also want to put a `fillColor` in the `att`.

```
bounds: [-10, 10, 10, -10]
keepAspectRatio: true
elements: [
	{type: "functiongraph", def: ["f:Math.cos(x)"]},
	{type: "inequality", def: ["e0"], att: {inverse:true, fillOpacity: 0.1}},
	{type: "circle", def: [[0,0],4]},
	{type: "curveunion", def: ["e1", "e2"], att: {fillColor: "yellow", fillOpacity: 0.6}}
]
```

```graph
bounds: [-10, 10, 10, -10]
keepAspectRatio: true
elements: [
	{type: "functiongraph", def: ["f:Math.cos(x)"]},
	{type: "inequality", def: ["e0"], att: {inverse:true, fillOpacity: 0.1}},
	{type: "circle", def: [[0,0],4]},
	{type: "curveunion", def: ["e1", "e2"], att: {fillColor: "yellow", fillOpacity: 0.6}}
]
```

### Ellipse

Ellipse creates an ellipse which takes two x,y points and a number for the length of the major axis

```
bounds: [-10, 10, 10, -10]
elements: [
	{type: "ellipse", def: [[0, 0],[5,0],20]}
]
```

```graph
bounds: [-10, 10, 10, -10]
keepAspectRatio: true
elements: [
	{type: "ellipse", def: [[0, 0],[5,0],6]}
]
```

### Functiongraph

Function creates an element based on a function and can use both x and y in the function.


```
bounds: [-10, 10, 10, -10]
elements: [
	{type: "functiongraph", def: ["f:Math.sin(x)"]}
]
```

```graph
bounds: [-10, 10, 10, -10]
elements: [
	{type: "functiongraph", def: ["f:Math.sin(x)"]}
]
```

### Glider

Creates a glider which lives on another element. Takes a element as a parameter `["e0"]`

```
bounds: [-10, 10, 10, -10]
keepAspectRatio: true
elements: [
	{type: "circle", def: [[0,2], 2]},
	{type: "glider", def: ["e0"]}
]
```

```graph
bounds: [-10, 10, 10, -10]
keepAspectRatio: true
elements: [
	{type: "circle", def: [[0,2], 2]},
	{type: "glider", def: ["e0"]}
]
```

### Incenter

Creates the incenter of a triangle from the three points taken as parameters `[[x,y],[x,y],[x,y]]`

```
bounds: [-10, 10, 10, -10]
keepAspectRatio: true
elements: [
	{type: "incenter", def: [[0,2],[2,1], [3,4]]}
]
```

```graph
bounds: [-10, 10, 10, -10]
keepAspectRatio: true
elements: [
	{type: "incenter", def: [[0,2],[2,1], [3,4]]}
]
```

### Inequality

Inequalities can be displayed by creating an element and in the and passing in another element as a parameter. The default is less than or equal to. To make it greater than or equal to in `att` set `"inverse": true` .

```
bounds: [-10, 10, 10, -10]
elements: [
	{type: "line", def: [[1,1],[0,0]]},
	{type: "inequality", def: ["e0"]}
]
```

```graph
bounds: [-10, 10, 10, -10]
elements: [
	{type: "line", def: [[1,1],[0,0]]},
	{type: "inequality", def: ["e0"]}
]
```

### Integral

Creates an integral of an existing function on the graph. Takes in an array for the min and max range of the integral and then the element that contains the function graph `[[-2.0, 2.0], "e0"`


```
bounds: [-10, 10, 10, -10]
elements: [
	{type: "functiongraph", def: ["2*x"]},
	{type: "integral", def: [[-2,2], "e0"]}
]
```

```graph
bounds: [-10, 10, 10, -10]
elements: [
	{type: "functiongraph", def: ["2*x"]},
	{type: "integral", def: [[-2,2], "e0"]}
]
```

### Intersection

Intersection displays a point where to graph elements intersect. It takes the index within the elements array starting at 0  with the letter "e" before it  like `"e0"` for which graph elements to use. 

```
bounds: [-10, 10, 10, -10]
elements: [
	{type: "line", def: [[0, 0],[1,1]]},
	{type: "line", def: [[-2,0],[1, -4]]},
	{type: "intersection", def: ["e0", "e1"]}
]
```

```graph
bounds: [-10, 10, 10, -10]
elements: [
	{type: "line", def: [[0, 0],[1,1]]},
	{type: "line", def: [[-2,0],[1, -4]]},
	{type: "intersection", def: ["e0", "e1"]}
]
```

### Line

Lines are created by defining a line with two points

```
bounds: [-10, 10, 10, -10]
elements: [
	{type: "line", def: [[0,0],[4,1]]}
]
```

```graph
bounds: [-10, 10, 10, -10]
elements: [
	{type: "line", def: [[0,0],[4,1]]}
]
```

### Parabola

Parabola creates a parabola on the graph and takes a point for the focus and a line for the directrix

```
bounds: [-10, 10, 10, -10]
elements: [
	{type: "parabola", def: [[2,0], [[-1,4],[-1,-4]]]}
]
```

```graph
bounds: [-10, 10, 10, -10]
elements: [
	{type: "parabola", def: [[2,0], [[-1,4],[-1,-4]]]}
]
```

### Parallel

Creates a line parallel to a line and goes through a point. Takes in a line for the first parameter and a point for the second.

```
bounds: [-10, 10, 10, -10]
elements: [
	{type: "line", def: [[1,2],[2,4]]},
	{type: "parallel", def: ["e0",[5,5]]}
]
```

```graph
bounds: [-10, 10, 10, -10]
elements: [
	{type: "line", def: [[1,2],[2,4]]},
	{type: "parallel", def: ["e0",[5,5]]}
]
```

### Perpendicular

Creates a line that is perpendicular to a line and goes through a point. Takes in a line for the first parameter which can be defined there or an existing element and then a point which can be defined or an existing element. 


```
bounds: [-10, 10, 10, -10]
elements: [
	{type: "line", def: [[1,2],[2,4]]},
	{type: "perpendicular", def: ["e0",[5,5]]}
]
```

```graph
bounds: [-10, 10, 10, -10]
elements: [
	{type: "line", def: [[1,2],[2,4]]},
	{type: "perpendicular", def: ["e0",[5,5]]}
]
```

### Point

Points are put onto the graph with an x and y definition

```
bounds: [-10,10,10,-10]
elements: [
	{type: "point", def: [1,1]}
]
```

```graph
bounds: [-10,10,10,-10]
elements: [
	{type: "point", def: [1,1]}
]
```

### Polygon

Polygon creates a polygon on the graph it takes in as many points as you give it

```
bounds: [-10, 10, 10, -10]
elements: [
	{type: "polygon", def: [[2,0], [-1,4], [3,4]]}
]
```

```graph
bounds: [-10, 10, 10, -10]
elements: [
	{type: "polygon", def: [[2,0], [-1,4], [3,4]]}
]
```

### Polygonalchain

Creates connected series of lines from an array of points `[[x,y],[x,y],...`

```
bounds: [-10, 10, 10, -10]
keepAspectRatio: true
elements: [
	{type: "polygonalchain", def: [[0,2],[2,1], [3,4]]}
]
```

```graph
bounds: [-10, 10, 10, -10]
keepAspectRatio: true
elements: [
	{type: "polygonalchain", def: [[0,2],[2,1], [3,4]]}
]
```

### RegularPolygon

Creates a regular polygon which takes two points the defines the baseline and a number defines the number of vertices `[[x,y],[x,y], vertices]`

```
bounds: [-10, 10, 10, -10]
keepAspectRatio: true
elements: [
	{type: "regularpolygon", def: [[0,2],[2,1], 5]}
]
```

```graph
bounds: [-10, 10, 10, -10]
keepAspectRatio: true
elements: [
	{type: "regularpolygon", def: [[0,2],[2,1], 5]}
]
```

### Riemannsum

Creates a riemannsum for a function that is given. The first parameter is a function, the second one is how many boxes to draw, the third one is the type or riemannsum `["function", #ofBoxes, type]`

Types
* left
* right
* middle
* lower
* upper
* random
* simpson
* trapezoidal

```
bounds: [-10, 10, 10, -10]
elements: [
	{type: "riemannsum", def: ["f:x", 10, "upper"]}
]
```

```graph
bounds: [-10, 10, 10, -10]
elements: [
	{type: "riemannsum", def: ["f:x", 10, "upper"]}
]
```

### Sector

Creates a sector based on three points. Takes three points as parameter `[[x,y],[x,y],[x,y]]`

```
bounds: [-10, 10, 10, -10]
keepAspectRatio: true
elements: [
	{type: "sector", def: [[0,2],[1,4],[4,-4]]}
]
```

```graph
bounds: [-10, 10, 10, -10]
keepAspectRatio: true
elements: [
	{type: "sector", def: [[0,2],[1,4],[4,-4]]}
]
```

### Semicircle

Semicircle creates a semicircle which takes two points and makes and ark between them

```
bounds: [-10, 10, 10, -10]
elements: [
	{type: "semicircle", def: [[0, 0],[6,0]]}
]
```

```graph
bounds: [-10, 10, 10, -10]
keepAspectRatio: true
elements: [
	{type: "semicircle", def: [[0, 0],[6,0]]}
]
```

### Slider

Creates a slider that you can use to change values of elements. in put takes two points for where to put the slider  and then an array that holds the range of the slider and the starting point `[[x,y],[x,y],[min,start,max]]`

```
bounds: [-10, 10, 10, -10]
elements: [
	{type: "slider", def: [[1,2],[3,2],[1,5,10]]}
]
```

```graph
bounds: [-10, 10, 10, -10]
elements: [
	{type: "slider", def: [[1,2],[3,2],[1,5,10]]}
]
```

### Stepfunction

Creates a step function which takes two arrays the first one for x values and the second for y values `[[x values], [y values]]`

```
bounds: [-10, 10, 10, -10]
keepAspectRatio: true
elements: [
	{type: "stepfunction", def: [[0,1,2,3,4,5], [1,3,0,2,2,1]]}
]
```

```graph
bounds: [-10, 10, 10, -10]
keepAspectRatio: true
elements: [
	{type: "stepfunction", def: [[0,1,2,3,4,5], [1,3,0,2,2,1]]}
]
```

### Tangent

Creates a tangent line based on where a glider is on an element. Takes a glider as a parameter `["e0"]`

```
bounds: [-10, 10, 10, -10]
keepAspectRatio: true
elements: [
	{type: "circle", def: [[0,2], 2]},
	{type: "glider", def: ["e0"]},
	{type: "tangent", def: ["e1"]}
]
```

```graph
bounds: [-10, 10, 10, -10]
keepAspectRatio: true
elements: [
	{type: "circle", def: [[0,2], 2]},
	{type: "glider", def: ["e0"]},
	{type: "tangent", def: ["e1"]}
]
```

### Tape Measure

Creates a tape measure that can be used to measure the distance between points. Takes tow points as parameters `[[x,y],[x,y]]`

```
bounds: [-10, 10, 10, -10]
elements: [
	{type: "tapemeasure", def: [[0,2], [2,1]]},
	{type: "point", def: [2,2]},
	{type: "point", def: [4,1]}
]
```

```graph
bounds: [-10, 10, 10, -10]
elements: [
	{type: "tapemeasure", def: [[0,2], [2,1]]},
	{type: "point", def: [2,2]},
	{type: "point", def: [4,1]}
]
```
