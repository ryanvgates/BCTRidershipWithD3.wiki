This tutorial is taken largely from [Let’s Make a Bar Chart](http://bost.ocks.org/mike/bar/).

# Getting Started

1. Fork or download [this repo](../)
2. Add appropriate references to your index.html

```html
<meta content="text/html;charset=utf-8" http-equiv="Content-Type">
<meta content="utf-8" http-equiv="encoding">
<!DOCTYPE html>
<html>
<head>
	<title></title>
	<script type="text/javascript" src="https://cdnjs.cloudflare.com/ajax/libs/d3/3.5.6/d3.min.js"></script>
	<link href="index.css" rel="stylesheet">
</head>
<body>
	<div class="chart"></div>
	<script type="text/javascript" src="index.js"></script>
</body>
</html>
```

* Who can tell me why the script below referencing our index.js is at the bottom of the body?

# Incorporating Data

## Creating the Skeleton

1. Add in the following code to create some skeleton elements

```javascript
d3.select(".chart")
	.selectAll("div")
	.data(inputData, function(d) { return d["Jan 2015"];})
	.enter().append("div");
```
* [`d3.select(".chart")`](https://github.com/mbostock/d3/wiki/Selections#d3_select) grabs our chart div from the html
* [`.selectAll("div")`](https://github.com/mbostock/d3/wiki/Selections#d3_selectAll) grabs all of the div elements it can find
* [`.data(inputData, function(d) { return d["Jan 2015"];})`](https://github.com/mbostock/d3/wiki/Selections#d3_selectAll) joins our data with div tags
    * [`.data()`](https://github.com/mbostock/d3/wiki/Selections#d3_selectAll) can accept a key function which allows us to handle complex objects
* `index.html` should render a blank page but there will be a div for each entry in the data

![Screenshot of empty div tags](https://github.com/ryanvgates/BCTRidershipWithD3/blob/gh-pages/images/EmptyDivs.png)

## Adding some text

1. Add the below line to the index.js file 

```javascript
.text(function(d){ return d.Name; });
```

* The [.text()](https://github.com/mbostock/d3/wiki/Selections#text) function adds text to the div tags that are created for each entry in the list.
* The end result will look like below

```javascript
d3.select(".chart")
	.selectAll("div")
	.enter().append("div")
	.text(function(d){ return d.Name; });
```
![Screenshot of a list of the routes](https://github.com/ryanvgates/BCTRidershipWithD3/blob/gh-pages/images/AfterAddingTheText.png)

# Making it look nicer

## Setting the width

1. Create the following variable and use it to set the width

```javascript
var x = d3.scale.linear()
	.domain([0, d3.max(inputData, function(d) { 
		return d["Jan 2015"];
	})])
	.range([0, 840]);

d3.select(".chart")
    .selectAll("div")
    .data(inputData, function(d) { return d["Jan 2015"];})
    .enter().append("div")
    .style("width", function(d) { 
      return x(d["Jan 2015"]) + "px"; 
    })
    .text(function(d){ return d.Name; });
```
* [`d3.scale.linear()`](https://github.com/mbostock/d3/wiki/Quantitative-Scales#linear) this helps establish relative sizing amongst elements
* [`d3.style()`](https://github.com/mbostock/d3/wiki/Selections#style) applies a uniform in-line style to all elements selected

![Screenshot of Inspect showing width attributes](https://github.com/ryanvgates/BCTRidershipWithD3/blob/gh-pages/images/AfterAddingTheWidth.png)

## Add some color

1. Add the following to your index.css file

```
.chart div {
	font: 10px sans-serif;
	background-color: steelblue;
	text-align: right;
	padding: 3px;
	margin: 1px;
	color: white;
}
```

* One significant benefit of d3 is that it's output is html and can be styled as you would an html element

It should now look something like the below.

![Screenshot after adding color](https://github.com/ryanvgates/BCTRidershipWithD3/blob/gh-pages/images/OutputAfterAddingColor.png)

# Sorting our data

1. Add the below line of code to sort the data

```javascript
inputData = inputData.sort(function(x,y) { 
    return y["Jan 2015"] - x["Jan 2015"]; 
});
```
* Here we are using the javascript [`.sort()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort) function to order our data.
* The end result looks like below.

![Screenshot after sorting the data](https://github.com/ryanvgates/BCTRidershipWithD3/blob/gh-pages/images/SortedTransitData.png)

# Add Data Values

1. Add the below javascript function to show the data values on mouse over

```javascript
.attr("title", function(d) { return d["Jan 2015"] + " riders for January 2015."})
```
* Here we're using the [`.attr()`](https://github.com/mbostock/d3/wiki/Selections#attr) function to set the title to create a tooltip effect

![](https://github.com/ryanvgates/BCTRidershipWithD3/blob/gh-pages/images/AfterAddingTheTitle.png)

## Formatting the Data
1. Add the below fragment to use the [`d3.format()`]() function to add comma separators
```javascript
d3.format(",")(d["Jan 2015"])
```
* The final code will look like below.
```javascript
d3.select(".chart")
	.selectAll("div")
	.data(inputData, function(d) { return d["Jan 2015"];})
	.enter().append("div")
	.attr("title", function(d) { return d3.format(",")(d["Jan 2015"]) + " riders for January 2015."})
	.style("width", function(d) { 
		return x(d["Jan 2015"]) + "px"; 
	})
	.text(function(d){ return d.Name; });
```
* And the output will look like this screenshot

![Screenshot with a formatted tooltip](https://github.com/ryanvgates/BCTRidershipWithD3/blob/gh-pages/images/FormattedTooltip.png)

# The End!