
# **D3BoxPlot**

## Sections

- [Sample](https://github.com/EikosPartners/jscatalyst/wiki/Box-Chart#sample)
- [Properties](https://github.com/EikosPartners/jscatalyst/wiki/Box-Chart#properties)
   - [dataModel](https://github.com/EikosPartners/jscatalyst/wiki/Box-Chart#datamodel)
   - [xaxisLabel](https://github.com/EikosPartners/jscatalyst/wiki/Bubble-Chart#metric)
   - [yaxisLabel](https://github.com/EikosPartners/jscatalyst/wiki/Bubble-Chart#ylabel)

### Sample

```html
<template>
  <div>
    <box-plot
     :dataModel="boxPlotData"
    />

  </div>
</template>

<script>

import {D3BoxPlot} from 'jscatalyst'
export default{
  data(){
    return{
        boxPlotData = []
    }
  },
  components:{
    boxPlot: D3BoxPlot
  }
}

</script>
```

### Properties

#### _**dataModel**_

Type: _Array_

The _dataModel_ for the **D3BoxPlot** takes the form of an array of objects and is empty by default.

The objects in the _dataModel_ do not have any required keys. Keys in the first data object represent the pool of possible keys in the following data objects. This means that all possible keys must exist in the first object of the `dataModel` array.

```js
boxPlotData = [
  {
    Q1: 20000,
    Q2: 15000,
    Q3: 8000,
    Q4: 20000
  },
  {
    Q1: 9879,
    Q2: 9323,
    Q3: 3294
  },
  {
    Q1: 5070,
    Q2: 9395,
    Q3: 17633,
    Q4: 5752
  },
  {
    Q1: 7343,
    Q2: 8675,
    Q3: 12121,
    Q4: 7557
  },
  {
    Q1: 9136,
    Q3: 4319,
    Q4: 5125
  }
];
```

#### _**metric**_ (Broken)

Type: _String_

The label of the X-axis. Default: "Year"

#### _**ylabel**_ (Broken)

Type: _String_

The label of the Y-axis. Default: "Revenue in $"


##### [<--- Back to Top](https://github.com/EikosPartners/jscatalyst/wiki/Box-Chart#sections)
