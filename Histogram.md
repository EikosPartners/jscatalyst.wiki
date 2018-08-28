# Histogram

## Sections


- [Sample](https://github.com/EikosPartners/jscatalyst/wiki/Histogram#sample)
- [Properties](https://github.com/EikosPartners/jscatalyst/wiki/Histogram#properties)
   - [dataModel](https://github.com/EikosPartners/jscatalyst/wiki/Histogram#datamodel)
      - [Object Keys](https://github.com/EikosPartners/jscatalyst/wiki/Histogram#datamodel-object-keys)
   - [xaxisLabel](https://github.com/EikosPartners/jscatalyst/wiki/Histogram#xaxislabel)
   - [yaxisLabel](https://github.com/EikosPartners/jscatalyst/wiki/Histogram#yaxislabel)


### Sample

```html
<template>
  <div>
    <D3-histogram :dataModel="histogramData"/>

  </div>
</template>

<script>

import {D3Histogram} from 'jscatalyst'
export default{
  data(){
    return{
      histogramData: [] // See dataModel property
    }
  },
  components:{
    D3histogram: D3Histogram
  }
}

</script>
```

### Properties

#### _**dataModel**_

Type: _Array_

The `dataModel` for the `D3Histogram` takes an array of Numbers. Each Number represents another point of data.

The `dataModel` is empty and will produce an error by default.

```js
```


##### [<--- Back to Top](https://github.com/EikosPartners/jscatalyst/wiki/Histogram#sections)
