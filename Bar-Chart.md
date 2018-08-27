
## Bar Chart

### Sections:

- [Properties](https://github.com/EikosPartners/jscatalyst/wiki/Bar-Chart#properties)
  - [dataModel](https://github.com/EikosPartners/jscatalyst/wiki/Bar-Chart#datamodel)
  - [xaxisLabel](https://github.com/EikosPartners/jscatalyst/wiki/Bar-Chart#xaxislabel)
  - [yaxisLabel](https://github.com/EikosPartners/jscatalyst/wiki/Bar-Chart#yaxislabel)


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

#### _**dataModel**_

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

#### _**xaxisLabel**_

Type: _String_

The `xaxisLabel` property sets the X-axis label rendered below the X-axis.

#### _**yaxisLabel**_

Type: _String_

The `yaxisLabel` property sets the Y-axis label rendered below the Y-axis.


##### [<--- Back to Top](https://github.com/EikosPartners/jscatalyst/wiki/Bar-Chart#sections)

---
