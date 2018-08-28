
# `D3Dendrogram`

## Sections 


- [Sample](https://github.com/EikosPartners/jscatalyst/wiki/Dendrogram#sample)
- [Properties](https://github.com/EikosPartners/jscatalyst/wiki/Dendrogram#properties)
   - [dataModel](https://github.com/EikosPartners/jscatalyst/wiki/Dendrogram#datamodel)
      - [Object Keys](https://github.com/EikosPartners/jscatalyst/wiki/Dendrogram#datamodel-object-keys)
 




### Sample

```html
<template>
  <div>
    <dendrogram-plot
     :dataModel="dendrogramData"
    />

  </div>
</template>

<script>

import {D3Dendrogram} from 'jscatalyst'
export default{
  data(){
    return{
        dendrogramData = []
    }
  },
  components:{
    dendrogramPlot: D3Dendrogram
  }
}

</script>
```

### Properties

#### _**dataModel**_

Type: _Array_

The `dataModel` for a `D3Dendrogram` is empty by default and takes an array of nested objects:

```js
dendrogramData = [
  {
    children: [
      {
        children: [
          {
            children: [],
            name: "f"
          },
          {
            children: [
              {
                children: [],
                name: "b"
              },
              {
                children: [
                  {
                    children: [
                      {
                        children: [],
                        name: "c"
                      },
                      {
                        children: [],
                        name: "d"
                      }
                    ],
                    name: "c-d"
                  },
                  {
                    children: [
                      {
                        children: [],
                        name: "a"
                      },
                      {
                        children: [],
                        name: "e"
                      }
                    ],
                    name: "a-e"
                  }
                ],
                name: "a-c-d-e"
              }
            ],
            name: "a-b-c-d-e"
          }
        ],
        name: "a-b-c-d-e-f"
      }
    ],
    name: "Root1"
  }
];
```

##### _**dataModel**_ Object Keys

- **children**

  ##### Type: _Array_

  The Children key pointes to a nested array of objects that represents th child nodes of this node.

- **name**

  ##### Type: _String_

  The name of the node, rendered beside the node.

##### [<--- Back to Top](https://github.com/EikosPartners/jscatalyst/wiki/Dendrogram#sections)
