Each Genotet component needs to support implementation of 4 classes - view, loader, controller and renderer.

We use a Chart example in this guide. We need 4 files:
* chart-view.js
* chart-loader.js
* chart-controller.js
* chart-renderer.js
All the above files are located under js/components/chart.

### chart-view.js

ChartView needs to inherit the base view class. Genotet uses [selfish.js](https://github.com/rwaldron/selfish) for js inheritance. The inheritance can be specified by the following syntax.
```js
var extObject = {
  // ChartView implementation
};
var ChartView = View.extend(extObject);
```

There is only one function ChartView has to implement - createHandlers. This function tells Genotet which loader/controller/renderer to use when launching ChartView.
```js
var extObject = {
  createHandlers: function() {
    this.loader = ChartLoader.new();
    this.controller = ChartController.new();
    this.renderer = ChartRenderer.new();
  }
};
```
You can use the base class of loader/controller/renderer if you do not need an implementation for ChartView, e.g.
```js
this.loader = Loader.new(); // will do nothing upon load
```

Each view in Genotet have its default load/control/render call. 
However, you may want to override them in chart-view.js for your purpose.
```js
  // in js/components/base/view.js
  load: function(para) {
    // the load call is passed to loader
    this.loader.load(para);
  },
  control: function() {
    // the control call is passed to the controller
    this.controller.display();
  },
  render: function() {
    // the render call is passed to the renderer
    this.renderer.render();
  },
```

Genotet will return a view object upon its creation. The above functions may be called once the view is ready.
```js
var view = CreateView("my view", "chart");
view.load({...});
view.render();
```

The loader/controller/renderer are aware of its belonging view. You can get the parent view by the loader/controller/renderer's _view_ attribute.

### chart-loader.js
Chart loader needs to provide data for the chart to render. The load function implements the load procedure.
Usually after loading is done, a call to the view's render() function is desired.
```js
load: function(para) {
  this.view.data = {
    points: [
      {x:10, y:30},
      {x:20, y:60},
      {x:50, y:50},
      {x:70, y:150},
      {x:100, y:20}
    ],
    color: "red"
  };
  this.view.render(); // after loading, notify the view to render
}
```
The load function can either be sync or async. 
If it is async, then you may need to add an async callback to render().

### chart-renderer.js
The renderer visualizes the data. The data is stored under _view.data_ usually.
The following code shows a simple example of rendering 5 circles.
```js
var extObject = {
  render: function() {
    // get the view this renderer belongs to
    var view = this.view;

    // clear previous drawing
    d3.select("#canvas" + view.viewid + " svg").remove();

    // use d3 to set an svg
    this.svg = d3.select("#canvas" + view.viewid).append("svg");
    // need to explicitly set svg size, otherwise it won't fill the view
    this.svg
      .style("width", "100%")
      .style("height", "100%")
      .style("background", "white");

    // renders the data using d3
    this.svg.selectAll("circle").data(view.data.points).enter()
      .append("circle")
      .attr("cx", function(d){ return d.x; })
      .attr("cy", function(d){ return d.y; })
      .attr("r", view.getViewWidth() / 100) // the circles get different radius when view is resized!
      .attr("fill", view.data.color);
  }
};
var ChartRenderer = Renderer.extend(extObject);
```
