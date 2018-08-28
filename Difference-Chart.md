# Difference Chart

## Sections


- [Sample](https://github.com/EikosPartners/jscatalyst/wiki/Difference-Chart#sample)
- [Properties](https://github.com/EikosPartners/jscatalyst/wiki/Difference-Chart#properties)
   - [dataModel](https://github.com/EikosPartners/jscatalyst/wiki/Difference-Chart#datamodel)
      - [Object Keys](https://github.com/EikosPartners/jscatalyst/wiki/Difference-Chart#datamodel-object-keys)
   - [metric](https://github.com/EikosPartners/jscatalyst/wiki/Difference-Chart#metric)
   - [dateFormat](https://github.com/EikosPartners/jscatalyst/wiki/Difference-Chart#dateformat)
   - [keys](https://github.com/EikosPartners/jscatalyst/wiki/Difference-Chart#keys)



### Sample

```html
<template>
  <div>


  </div>
</template>

<script>

import {D3DifferenceChart} from 'jscatalyst'
export default{
  data(){
    return{
        differenceChartData = []
    }
  },
  components:{
    differenceChart: D3DifferenceChart
  }
}

</script>
```

### Properties

#### _**dataModel**_

Type: _Array_

The `dataModel` for the `D3DifferenceChart` takes the form of an array of objects and is empty by default.

```js
differenceChartData = [
  { date: "2017-01-01", expected: 100, actual: 50 },
  { date: "2017-01-05", expected: 30, actual: 50 },
  { date: "2017-01-10", expected: 45, actual: 90 },
  { date: "2017-01-15", expected: 110, actual: 150 },
  { date: "2017-01-20", expected: 90, actual: 130 },
  { date: "2017-01-25", expected: 80, actual: 50 },
  { date: "2017-01-30", expected: 150, actual: 60 },
  { date: "2017-02-04", expected: 100, actual: 30 }
];
```

#### **dataModel** Object Keys

- **date**

  Type: _String_

  Takes a date written as a string in the form `"YYYY-MM-DD"` by default.
  This format can be changed using the the `dateFormat` property.

- **expected**

  Type: _Number_

  Represents the expected value of this data point.

- **actual**

  Type: _Number_

  Represent th actual value of this data point.

#### _**metric**_

Type: _String_

The label of the Y-Axis.

#### _**dateFormat**_

Type: _String_

String representing the expected format of the _`date`_ key in the `dataModel`. Default `YYYY-MM-DD`

#### _**keys**_

Type: _Array_

The _keys_ property takes an array of strings. Its indicated function is to allow the developer the ability to overwrite the "actual" and "expected" keys in the _dataModel_. However this appears to be broken.

##### [<--- Back to Top](https://github.com/EikosPartners/jscatalyst/wiki/Difference-Chart#sections)
