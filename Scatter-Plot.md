# Scatter Plot

## Sections


- [Sample](https://github.com/EikosPartners/jscatalyst/wiki/Scatter-Plot#sample)
- [Properties](https://github.com/EikosPartners/jscatalyst/wiki/Scatter-Plot#properties)
   - [dataModel](https://github.com/EikosPartners/jscatalyst/wiki/Scatter-Plot#datamodel)
      - [Object Keys](https://github.com/EikosPartners/jscatalyst/wiki/Scatter-Plot#datamodel-object-keys)
   

### Sample

**NOTE: ADD scatter-plot tag to template**

```html
<template>
  <div>

  </div>
</template>

<script>

import {D3ScatterPlot} from 'jscatalyst'
export default{
  data(){
    return{
      scatterPlotData: [] // See dataModel property
    }
  },
  components:{
    scatterPlot: D3ScatterPlot
  }
}

</script>
```

### Properties

#### _**dataModel**_

Type: _Array_

The `dataModel` for `D3ScatterPlot` takes an array of objects, with each object representing a unique data point.

```js
scatterPlotData = [
  {
    Value1: "Office 1",
    Value2: "AL",
    x: 70,
    y: 4
  },
  {
    Value1: "Office 2",
    Value2: "MA",
    x: 120,
    y: 3
  },
  {
    Value1: "Office 3",
    Value2: "CA",
    x: 70,
    y: 4
  },
  {
    Value1: "Office 4",
    Value2: "AL",
    x: 50,
    y: 4
  },
  {
    Value1: "Office 5",
    Value2: "AL",
    x: 110,
    y: 2
  },
  {
    Value1: "Office 6",
    Value2: "CA",
    x: 110,
    y: 2
  },
  {
    Value1: "Office 7",
    Value2: "CA",
    x: 110,
    y: 2
  },
  {
    Value1: "Office 8",
    Value2: "MA",
    x: 130,
    y: 3
  },
  {
    Value1: "Office 9",
    Value2: "MA",
    x: 90,
    y: 2
  },
  {
    Value1: "Office 10",
    Value2: "AL",
    x: 90,
    y: 3
  },
  {
    Value1: "Office 11",
    Value2: "MA",
    x: 120,
    y: 1
  },
  {
    Value1: "Office 12",
    Value2: "CA",
    x: 110,
    y: 6
  },
  {
    Value1: "Office 13",
    Value2: "CA",
    x: 120,
    y: 1
  }
];
```

#### _**dataModel**_ Object Keys:

- **Value1**

  Type: _String_ or _Number_

  Label / description of datapoint

- **Value2**

  Type: _String_ or _Number_

  Defines the group to which this data point belongs. Changes rendered color according to group.

- **x**

  Type: _Number_

  X coordinate and independent variable

- **y**

  Type: _Number_

  Y coordinate and dependent variable

##### [<--- Back to Top](https://github.com/EikosPartners/jscatalyst/wiki/Scatter-Plot#sections)
