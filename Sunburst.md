# Sunburst 

## Sections


- [Sample](https://github.com/EikosPartners/jscatalyst/wiki/Sunburst#sample)
- [Properties](https://github.com/EikosPartners/jscatalyst/wiki/Sunburst#properties)
   - [dataModel](https://github.com/EikosPartners/jscatalyst/wiki/Sunburst#datamodel)
      - [Object Keys](https://github.com/EikosPartners/jscatalyst/wiki/Sunburst#datamodel-object-keys)
   


### Sample

```html
<template>
  <div>
    <sunburst :dataModel="sunburstData"/>
  </div>
</template>

<script>

import {D3Sunburst} from 'jscatalyst'
export default{
  data(){
    return{
      sunburstData: [] // See dataModel property
    }
  },
  components:{
    sunburst: D3Sunburst
  }
}

</script>
```

### Properties

#### _**dataModel**_

Type: _Array_

The _dataModel_ of **D3Sunburst** takes an array of objects, with each object representing a unique data point.

#### _**dataModel**_ Object Keys

- **name**

  Type: _String_

  Data point label.

- **children**

  Type: _Array_

  Array of objects. An object with children may not have a size.

- **size**

  Type: _Number_

  The value of the datapoint. Can only be placed on an object in the child array. Used instead of the "children" key.

##### [<--- Back to Top](https://github.com/EikosPartners/jscatalyst/wiki/Sunburst#sections)
