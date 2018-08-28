# Heat Map

## Sections


- [Sample](https://github.com/EikosPartners/jscatalyst/wiki/Heat-Map#sample)
- [Properties](https://github.com/EikosPartners/jscatalyst/wiki/Heat-Map#properties)
   - [dataModel](https://github.com/EikosPartners/jscatalyst/wiki/Heat-Map#datamodel)
      - [Object Keys](https://github.com/EikosPartners/jscatalyst/wiki/Heat-Map#datamodel-object-keys)
   - [alertText](https://github.com/EikosPartners/jscatalyst/wiki/Heat-Map#alerttext)


>Note: Heat map will not render without access to ThemePlugin from jscatalyst and the store. ( See [setup](#setup) above)

### Sample

```html
<template>
  <div>

    <heat-map
    :dataModel="heatMapData"
    alertText="Volume Label"
    />

  </div>
</template>

<script>

import {D3HeatMap} from 'jscatalyst'
export default{
  data(){
    return{
      heatMapData: [] // See dataModel property
    }
  },
  components:{
    heatMap: D3HeatMap
  }
}

</script>
```

### Properties

#### _**dataModel**_

Type: _Array_

The _dataModel_ for the **D3HeatMap** takes an array of objects. Each object represents one data point:

```js
heatMapData = [
  {
    date: "2017-11-30",
    volume: 2
  },
  {
    date: "2017-11-29",
    volume: 0
  },
  {
    date: "2017-11-30",
    volume: 0
  },
  {
    date: "2017-11-28",
    volume: 1
  },
  {
    date: "2017-11-27",
    volume: 0
  },
  {
    date: "2017-11-28",
    volume: 0
  },
  {
    date: "2017-11-26",
    volume: 1
  },
  {
    date: "2017-11-25",
    volume: 1
  },
  {
    date: "2017-11-24",
    volume: 0
  }
];
```

#### _**dataModel**_ Object Keys:

- **date**

  Type: _String_

  Defines location of data point on the heat map matrix. See `dateFormat` property.

- **volume**

  Type: _Number_

  The value of the data point. Affects the visual "heat" or color of the data point in the matrix heat map. See the **alertText** property.

  Default: # of incidents

#### _**alertText**_

Type: _String_

The name of the data defined in the `volume` of the `dataModel`.

Default: "Incident"


##### [<--- Back to Top](https://github.com/EikosPartners/jscatalyst/wiki/Heat-Map#sections)
