# Two Line Plot

## Sections


- [Sample](https://github.com/EikosPartners/jscatalyst/wiki/Two-Line-Plot#sample)
- [Properties](https://github.com/EikosPartners/jscatalyst/wiki/Two-Line-Plot#properties)
   - [dataModel](https://github.com/EikosPartners/jscatalyst/wiki/Two-Line-Plot#datamodel)
      - [Object Keys](https://github.com/EikosPartners/jscatalyst/wiki/Two-Line-Plot#datamodel-object-keys)
   - [metric](https://github.com/EikosPartners/jscatalyst/wiki/Two-Line-Plot#metric)
   - [metric2](https://github.com/EikosPartners/jscatalyst/wiki/Two-Line-Plot#metric2)
   - [dateFormat](https://github.com/EikosPartners/jscatalyst/wiki/Two-Line-Plot#dateformat)


### Sample

```html
<template>
  <div>
    <two-line-plot
      :dataModel="twoLinePlotData"
      :dataModel2="linePlotData"
      metric="hi"
      metric2="hello"
      style="stroke: #00ff00"
    />

  </div>
</template>

<script>

import {D3TwoLinePlot} from 'jscatalyst'
export default{
  data(){
    return{
      twoLinePlotData: [] // See dataModel property
    }
  },
  components:{
    twoLinePlot: D3TwoLinePlot
  }
}

</script>
```

### Properties

#### _**dataModel**_ and _**dataModel2**_

Type: _Array_

The **D3TwoLinePlot** takes two data models: one for each line. Both _dataModel_ and _dataModel2_ are arrays of objects, with each object representing a unique data point.

**NOTE: Using the same dataModel for both lines will cause them to render on top of eachother. Use LinePlotData as the other sample data.**

```js
export const twoLinePlotData = [
  {
    id: 2022,
    dashboard_metric: "Ticket Volume",
    object_id: 1,
    date: "2017-06-01",
    value: 220,
    period: 604800,
    time: null,
    object_type: 9
  },
  {
    id: 2052,
    dashboard_metric: "Ticket Volume",
    object_id: 2,
    date: "2017-09-01",
    value: 319,
    period: 2592000,
    time: null,
    object_type: 9
  },
  {
    id: 2038,
    dashboard_metric: "Ticket Volume",
    object_id: 3,
    date: "2017-04-01",
    value: 147,
    period: 604800,
    time: null,
    object_type: 9
  },
  {
    id: 2081,
    dashboard_metric: "Ticket Volume",
    object_id: 4,
    date: "2017-02-01",
    value: 27,
    period: 86400,
    time: null,
    object_type: 9
  },
  {
    id: 2080,
    dashboard_metric: "Ticket Volume",
    object_id: 5,
    date: "2017-01-01",
    value: 0,
    period: 86400,
    time: null,
    object_type: 9
  },
  {
    id: 2060,
    dashboard_metric: "Ticket Volume",
    object_id: 6,
    date: "2017-07-01",
    value: 140,
    period: 86400,
    time: null,
    object_type: 9
  },
  {
    id: 2080,
    dashboard_metric: "Ticket Volume",
    object_id: 7,
    date: "2017-08-01",
    value: 240,
    period: 86400,
    time: null,
    object_type: 9
  }
];
```

#### _**dataModel**_ Object Keys

- **date**

  Type: _String_

  The independent variable (X value).

- **value**

  Type: _Number_

  The value of the datapoint. Can only be placed on an object in the child array. Used instead of the "children" key.

- **id**

  Type: _String_

- **dashboard_metric**

  Type: _String_


- **object_id**

  Type: _String_


- **period**

  Type: _String_



- **time**

  Type: _String_


- **object_type**

  Type: _String_


#### _**metric**_

Type: _String_

Line 1 label

#### _**metric2**_

Type: _String_

Line 2 label

#### _**dateFormat**_

Type: _String_

Set the format of the _`date`_ key according to valid D3 Date formats.

Default: `"YYYY-MM-DD"`

##### [<--- Back to Top](https://github.com/EikosPartners/jscatalyst/wiki/Two-Line-Plot#sections)

