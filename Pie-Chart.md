# Pie Chart

## Sections

- [Sample](https://github.com/EikosPartners/jscatalyst/wiki/Pie-Chart#sample)
- [Properties](https://github.com/EikosPartners/jscatalyst/wiki/Pie-Chart#properties)
   - [dataModel](https://github.com/EikosPartners/jscatalyst/wiki/Pie-Chart#datamodel)
      - [Object Keys](https://github.com/EikosPartners/jscatalyst/wiki/Pie-Chart#datamodel-object-keys)
   - [units](https://github.com/EikosPartners/jscatalyst/wiki/Pie-Chart#units)
   - [donutWidth](https://github.com/EikosPartners/jscatalyst/wiki/Pie-Chart#donutwidth)
   - [pieColors](https://github.com/EikosPartners/jscatalyst/wiki/Pie-Chart#piecolors)


### Sample

```html
<template>
  <div>

  </div>
</template>

<script>

import {D3PieChart} from 'jscatalyst'
export default{
  data(){
    return{
      pieChartData: [] // See dataModel property
    }
  },
  components:{
    pieChart: D3PieChart
  }
}

</script>
```

### Properties

#### _**dataModel**_

Type: _Array_

The _dataModel_ of **D3PieChart** takes an array of objects, with each object representing a unique data point.

```js
pieChartData = [
  {
    label: "Infrastructure",
    value: 100
  },
  {
    label: "Education",
    value: 35
  },
  {
    label: "Health",
    value: 75
  },
  {
    label: "Military",
    value: 90
  }
];
```

#### _**dataModel**_ Object Keys:

- **label**

  Type: _String_

  The **label** key provides the name of this "slice" of data in the pie chart.

- **value**

  Type: _Number_

  The measured data.

  > **NOTE: The JSCatalyst Component indicates this can be a string. String breaks the Pie**

#### _**units**_

Type: _String_

Indicates which unit of measure the data is measured.

> **NOTE: This does not work as expected**

#### _**donutWidth**_

Type: _Number_

Turns pie into a "donut". Changes the width of the donut.

#### _**pieColors**_

Type: _Array_

List of possible pie chart colors.

> **NOTE: Depricated-- Mentioned in Documentation but no longer a property**


##### [<--- Back to Top](https://github.com/EikosPartners/jscatalyst/wiki/Pie-Chart#sections)
