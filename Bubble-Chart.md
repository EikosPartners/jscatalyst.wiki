# Bubble Chart

## Sections

- [Sample](https://github.com/EikosPartners/jscatalyst/wiki/Bubble-Chart#sample)
- [Properties](https://github.com/EikosPartners/jscatalyst/wiki/Bubble-Chart#properties)
   - [dataModel](https://github.com/EikosPartners/jscatalyst/wiki/Bubble-Chart#datamodel)
      - [Object Keys](https://github.com/EikosPartners/jscatalyst/wiki/Bubble-Chart#datamodel-object-keys)
   - [xaxisLabel](https://github.com/EikosPartners/jscatalyst/wiki/Bubble-Chart#xaxislabel)
   - [yaxisLabel](https://github.com/EikosPartners/jscatalyst/wiki/Bubble-Chart#yaxislabel)
### Sample

```html
<template>
  <div>
    <bubble-chart
    :dataModel="bubbleChartData"
    title="Hello"
    isTime="false"
    type="category"
    />
  </div>
</template>

<script>

import {D3BubbleChart} from 'jscatalyst'
export default{
  data(){
    return{
      bubbleChartData:[{}, {}]
    }
  },
  components:{
    bubbleChart: D3BubbleChart
  }
}

</script>
```

### Properties

#### _**dataModel**_

Type: _Array_

The _dataModel_ property of the **D3BubbleChart** takes the form of an array of objects and is empty by default.

```html
<bubble-chart :dataModel="[{}, {}]"/>
```

Each object represents a data point ("bubble") defined by its keys: `x`, `y`, `value`, and `label`.

```js
bubbleChartData = [
  { x: 40, y: 10, value: 30, label: "Datum" },
  { x: 2, y: 90, value: 9, label: "Datum2" },
  { x: 5, y: 20, value: 25, label: "Datum3" },
  { x: 80, y: 2, value: 43, label: "Datum4" }
];
```

#### _**dataModel**_ Object Keys

- **x**

  - Type: _Number_
  - Value of the X-coordinate.

- **y**

  - Type: _Number_
  - Value of the Y-coordinate.

- **value**

  - Type: _Number_
  - Magnitude of the data point and diameter of the "bubble".

- **label**
  - Type: _String_
  - Title of the data point. Rendered in a pop-up box that appears when hovering over a bubble.

#### _**xaxisLabel**_

Type: _String_

The _xaxisLabel_ property sets the X-axis label rendered below the X-axis.

#### _**yaxisLabel**_

Type: _String_

The _yaxisLabel_ property sets the Y-axis label rendered below the Y-axis.

#### _**isTime**_

Type: _Boolean_

#### _**type**_

Type: _String_

#### _**currentCategories**_

Type: _Array_



##### [<--- Back to Top](https://github.com/EikosPartners/jscatalyst/wiki/Bubble-Chart#sections)
