# D3 Chart Documentation 

## Universal Chart Properties

The following properties exist in each JSCatalyst chart:

### _**propID**_ 
    
  Type: _String_

  The html element 'id' in the DOM.

  Default: A generic identifier like 'container-barchart'

### _**title**_ 

  Type: _String_

  Text rendered as the title of the chart


### _**dataModel**_

  The dataModel property is an essential of using all of the JSCatalyst components. Although the form of the dataModel is not the same across all of the different charts, they all must have a dataModel in order to render any information. The documentation for each JSCatalyst component will explain how to format the dataModel for that chart. 


---

## Bar Chart

```html
<template>
  <div>
    <bar-chart
    :dataModel="barChartData"
    title="title"
    propID='example-bar-chart'
    yaxisLabel="Y Axis"
    xaxisLabel="X Axis"
    />
  </div>
</template>

<script>

import {D3BarChart} from 'jscatalyst'
export default{
  data(){
    return{
      barChartData:[
        {x: , y: }
      ]
    }
  },
  components:{
    barChart: D3BarChart
  }
}

</script>
```

### Properties

#### _`dataModel`_

Type: _Array_

The `dataModel` property of the `D3BarChart` takes the form of an array of objects and is empty by default.

```html
<bar-chart :dataModel="[{}, {}]"/>
```

Each object represents a data point defined by its keys `x` and `y`.

```js
barChartData = [
  { x: "08-10-2018", y: 32 },
  { x: "08-11-2018", y: 18 },
  { x: "08-12-2018", y: 24 }
];
```

#### _`xaxisLabel`_

Type: _String_

The `xaxisLabel` property sets the X-axis label rendered below the X-axis.

#### _`yaxisLabel`_

Type: _String_

The `yaxisLabel` property sets the Y-axis label rendered below the Y-axis.

## `Developer Notes`:

##### [<--- Back to Top](https://github.com/EikosPartners/jscatalyst/wiki/d3-chart-documentation)

---
