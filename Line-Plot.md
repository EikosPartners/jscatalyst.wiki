# Line Plot

## Sections

- [Sample](https://github.com/EikosPartners/jscatalyst/wiki/Line-Plot#sample)
- [Properties](https://github.com/EikosPartners/jscatalyst/wiki/Line-Plot#properties)
   - [dataModel](https://github.com/EikosPartners/jscatalyst/wiki/Line-Plot#datamodel)
      - [Object Keys](https://github.com/EikosPartners/jscatalyst/wiki/Line-Plot#datamodel-object-keys)
   - [dateFormat](https://github.com/EikosPartners/jscatalyst/wiki/Line-Plot#dateformat)
   - [metric](https://github.com/EikosPartners/jscatalyst/wiki/Line-Plot#metric)
   - [color](https://github.com/EikosPartners/jscatalyst/wiki/Line-Plot#color)


### Sample

```html
<template>
  <div>
    <line-plot  :dataModel="linePlotData" metric="Sample Metric" />
  </div>
</template>

<script>

import {D3LinePlot} from 'jscatalyst'
export default{
  data(){
    return{
      linePlotData: [] // See dataModel property
    }
  },
  components:{
    linePlot: D3LinePlot
  }
}

</script>
```

### Properties

#### _**dataModel**_

Type: _Array_

The _dataModel_ of **D3Lineplot** takes an array of objects, with each object representing a unique data point.

> Sample data provided used keys that have no obviuous function

```js
export const linePlotData = [
  {
    id: 2922,
    dashboard_metric: "Ticket Volume",
    object_id: 1,
    date: "2017-06-01",
    value: 120,
    period: 604800,
    time: null,
    object_type: 9
  },
  {
    id: 2952,
    dashboard_metric: "Ticket Volume",
    object_id: 2,
    date: "2017-09-01",
    value: 21,
    period: 2592000,
    time: null,
    object_type: 9
  },
  {
    id: 2938,
    dashboard_metric: "Ticket Volume",
    object_id: 3,
    date: "2017-04-01",
    value: 193,
    period: 604800,
    time: null,
    object_type: 9
  },
  {
    id: 2581,
    dashboard_metric: "Ticket Volume",
    object_id: 4,
    date: "2017-02-01",
    value: 313,
    period: 86400,
    time: null,
    object_type: 9
  }
];
```

#### `dataModel` Object Keys:

- **date**

  Type: _String_

  The _date_ key points to a date string written in valid date format.

- **value**

  Type: _Number_

  The actual value of the data point

- **id**

  Type: _String_

  **NO DISCERNIBLE FUNCTION**

- **dashboard_metric**

  Type: _String_

  > NO DISCERNIBLE FUNCTION

- **object_id**

  Type: _String_

  > NO DISCERNIBLE FUNCTION

- **period**

  Type: _String_

  > NO DISCERNIBLE FUNCTION

- **time**

  Type: _String_

  > NO DISCERNIBLE FUNCTION

- **object_type**

  Type: _String_

  > NO DISCERNIBLE FUNCTION

#### _**dateFormat**_

Type: _String_

Set the format of the `dataModel.date` according to valid D3 Date formats.

Default: `"YYYY-MM-DD"`

#### _**metric**_

Type: _String_

Label of the data measured. Rendered in hover box and as label for Y-Axis

Default: `"Metric"`

#### _**color**_

Type: _String_

Set the color of the graph

> NOTE: This does nothing

Default: "black"


##### [<--- Back to Top](https://github.com/EikosPartners/jscatalyst/wiki/Line-Plot#sections)
