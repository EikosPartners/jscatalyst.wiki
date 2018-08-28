# Force Directed Graph

> Note: The _Force Directed Graph_ exports as _`D3ForceGraph`_.


## Sections

- [Sample](https://github.com/EikosPartners/jscatalyst/wiki/Force-Graph#sample)
- [Properties](https://github.com/EikosPartners/jscatalyst/wiki/Force-Graph#properties)
   - [dataModel](https://github.com/EikosPartners/jscatalyst/wiki/Force-Graph#datamodel)
      - [Object Keys](https://github.com/EikosPartners/jscatalyst/wiki/Force-Graph#datamodel-object-keys)
   - [xaxisLabel](https://github.com/EikosPartners/jscatalyst/wiki/Bullet-Chart#xaxislabel)
   - [yaxisLabel](https://github.com/EikosPartners/jscatalyst/wiki/Bullet-Chart#yaxislabel)


### Sample

```html
<template>
  <div>
    <force-graph
      :dataModel="forceDirectedGraphData"
      title="Title"
    />
  </div>
</template>

<script>

import {D3ForceGraph} from 'jscatalyst'
export default{
  data(){
    return{
        forceGraphData = {}
    }
  },
  components:{
    forceGraph: D3ForceGraph
  }
}

</script>
```

### Properties

#### _**dataModel**_

Type: _Object_

The _dataModel_ for the _**D3ForceGraph**_ is empty by default. Sample Data:

```js
forceDirectedGraphData = {
  nodes: [
    { id: "Myriel", group: 9 },
    { id: "Napoleon", group: 1 },
    { id: "Mlle.Baptistine", group: 1 },
    { id: "Mme.Magloire", group: 1 },
    { id: "CountessdeLo", group: 2 },
    { id: "Geborand", group: 1 },
    { id: "Champtercier", group: 3 },
    { id: "Cravatte", group: 1 },
    { id: "Count", group: 4 },
    { id: "OldMan", group: 1 }
  ],
  links: [
    { source: "Napoleon", target: "Myriel", value: 1 },
    { source: "CountessdeLo", target: "Count", value: 18 },
    { source: "OldMan", target: "Cravette", value: 100 },
    { source: "Geborand", target: "Myriel", value: 15 }
  ]
};
```

##### _**dataModel**_ Object Keys

- **nodes**

  Type: _Array_

  Takes an array of objects representing the nodes of the graph.

  - **id**

    Type: _String_

    The name of the node. Used to produce links between this and other nodes.

  - **group**

    type: _Number_

    The group to which a node belongs determines the node's color and rendered grouping

- **links**

  Type: _Array_

  Takes an array of objects that defines the rended connections between two specific nodes.

  - **source**

    Type: _String_

    The id of the first node in this link. ID must match EXACTLY and existing node id.

  - **target**

    Type: _String_

    The id of the second node in this link. ID must match EXACTLY and existing node id.

  - **value**

    Type: _Number_

    Visually alters the thickness of the rendered link.

##### [<--- Back to Top](https://github.com/EikosPartners/jscatalyst/wiki/Force-Graph#sections)
