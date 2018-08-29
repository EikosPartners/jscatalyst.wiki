# Stacked Bar Chart 

## Sections


- [Sample](https://github.com/EikosPartners/jscatalyst/wiki/Stacked-Bar-Chart#sample)
- [Properties](https://github.com/EikosPartners/jscatalyst/wiki/Stacked-Bar-Chart#properties)
   - [dataModel](https://github.com/EikosPartners/jscatalyst/wiki/Stacked-Bar-Chart#datamodel)
      - [Object Keys](https://github.com/EikosPartners/jscatalyst/wiki/Stacked-Bar-Chart#datamodel-object-keys)
   - [xaxisLabel](https://github.com/EikosPartners/jscatalyst/wiki/Stacked-Bar-Chart#xaxislabel)
   - [yaxisLabel](https://github.com/EikosPartners/jscatalyst/wiki/Stacked-Bar-Chart#yaxislabel)
   - [dateFormat](https://github.com/EikosPartners/jscatalyst/wiki/Stacked-Bar-Chart#dateformat)


### Sample

```html
<template>
  <div>
    <stacked-bar-chart
      :dataModel="stackedBarChartData"
      xaxisLabel="xaxis test"
      yaxisLabel="yaxis test"
      dateFormat="MM/DD/YY"
    />

  </div>
</template>

<script>

import {D3StackedBarChart} from 'jscatalyst'
export default{
  data(){
    return{
      stackedBArChartData: [] // See dataModel property
    }
  },
  components:{
    stackedBarChart: D3StackedBarChart
  }
}

</script>
```

### Properties

#### _**dataModel**_

Type: _Array_

The `dataModel` of `D3StackedBarChart` takes an array of objects, with each object representing a unique data point.

```js
stackedBarChartData = [
  { date: "1/1/17", A: 20, B: 5, C: 10 },
  { date: "1/2/17", A: 25, B: 10, C: 20 },
  { date: "1/3/17", A: 2, B: 7, C: 18 },
  { date: "1/4/17", A: 25, B: 5, C: 26 },
  { date: "1/5/17", A: 23, B: 9, C: 11 },
  { date: "1/6/17", A: 29, B: 16, C: 14 },
  { date: "1/7/17", A: 26, B: 4, C: 18 },
  { date: "1/8/17", A: 23, B: 7, C: 14 },
  { date: "1/9/17", A: 28, B: 9, C: 15 },
  { date: "1/10/17", A: 23, B: 16, C: 19 },
  { date: "1/11/17", A: 16, B: 5, C: 13 },
  { date: "1/12/17", A: 26, B: 12, C: 11 }
];
```

#### _**dataModel**_ Object Keys:

- **Month**

  Type: _String_

  X-Axis value instead of date.

- **date**

  Type: _String_

  X-Axis value instead of month. See DateFormat property.

- **A**

  Type: _Number_

  First Y-Axis value

- **B**

  Type: _Number_

  Second Y-Axis Value

- **C**

  Type: _Number_

  Third Y-Axis Value

#### _**xaxisLabel**_

Type: _String_

X-Axis label.

#### _**yaxisLabel**_ 

Type: _String_

Y-Axis Label

#### _**dateFormat**_

Type: _String_

Set the format of the _`date`_ key according to valid D3 Date formats.

Default: `"MMMM"`

##### [<--- Back to Top](https://github.com/EikosPartners/jscatalyst/wiki/Stacked-Bar-Chart#sections)
