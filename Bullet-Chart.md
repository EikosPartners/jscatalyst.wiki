
# Bullet Chart 

## Sections

- [Sample](https://github.com/EikosPartners/jscatalyst/wiki/Bullet-Chart#sample)
- [Properties](https://github.com/EikosPartners/jscatalyst/wiki/Bullet-Chart#properties)
   - [dataModel](https://github.com/EikosPartners/jscatalyst/wiki/Bullet-Chart#datamodel)
      - [Object Keys](https://github.com/EikosPartners/jscatalyst/wiki/Bullet-Chart#datamodel-object-keys)
   - [xaxisLabel](https://github.com/EikosPartners/jscatalyst/wiki/Bullet-Chart#xaxislabel)
   - [yaxisLabel](https://github.com/EikosPartners/jscatalyst/wiki/Bullet-Chart#yaxislabel)



### Sample

```html
<template>
  <div>
    <bullet-chart
    :dataModel="bulletChartData"
    isStock="true"
    />
  </div>
</template>

<script>

import {D3BulletChart} from 'jscatalyst'
export default{
  data(){
    return{
      bulletChartData:[
          {
          "title":"Revenue",
          "subtitle":"US$, in thousands",
          "ranges":[150,225,300],
          "measures":[220,270],
          "markers":[250]
          }
        ]
    }
  },
  components:{
    bulletChart: D3BulletChart
  }
}

</script>
```

### Properties

#### _*dataModel**_

Type: _Array_

The `dataModel` for the `D3BulletChart` takes the form of an array of objects. The chart has the following sample data by default:

```js
bulletChartData = [
  {
    title: "Revenue",
    subtitle: "US$, in thousands",
    ranges: [150, 225, 300],
    measures: [220, 270],
    markers: [250]
  }
];
```

##### _**datModel**_ Object Keys

- `title`

  ##### Type: _String_

  The text rendered as the title of this data set.

- `subtitle`

  ##### Type: _String_

  The text rendered as the subtitle of this data set.

- `ranges`

  ##### Type: _Array_

  Takes an array of up to 3 _Numbers_. The numbers in the array represent _bad_, _ok_, and _good_ values. These  
   are reflected in the shading of the chart:

  `[bad, ok, good] = [light shading, medium shading, dark shading]`

  The final value will also reflect the right boudary of the chart.

- `measures`

  ##### Type: _Array_

  Takes and array of 1 or 2 _Numbers_. These represent the actual values of the chart. Represented by a horizontal bar at the center of the chart.

- `markers`

  ##### Type: _Array_

  Takes and array of 1 or more _Numbers_. Renders vertical line markers at the specified values on the chart.

#### _`isStock`_

Type: _Boolean_

Used to vizualize live stock, default false.

-- **Currently no obvious fucntion** --

## `Developer Notes`:

- No obvious function of isStock. isStock gives error "Expecting boolean recieved string. isStock='True'"

- Add images

##### [<--- Back to Table of Contents](#table-of-contents)

---