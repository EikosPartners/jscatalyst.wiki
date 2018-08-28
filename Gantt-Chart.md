# Gantt Chart

## Sections

- [Sample](https://github.com/EikosPartners/jscatalyst/wiki/Gantt-Chart#sample)
- [Properties](https://github.com/EikosPartners/jscatalyst/wiki/Gantt-Chart#properties)
   - [dataModel](https://github.com/EikosPartners/jscatalyst/wiki/Gantt-Chart#datamodel)
      - [Object Keys](https://github.com/EikosPartners/jscatalyst/wiki/Gantt-Chart#datamodel-object-keys)
   - [dateFormat](https://github.com/EikosPartners/jscatalyst/wiki/Gantt-Chart#dateformat)
   - [taskStatuses](https://github.com/EikosPartners/jscatalyst/wiki/Gantt-Chart#taskstatuses)
   - [actual](https://github.com/EikosPartners/jscatalyst/wiki/Gantt-Chart#actual)




### Sample

```html
<template>
  <div>
    <gantt-chart
      :dataModel="ganttChartData"
      style="height:100%"
    />
  </div>
</template>

<script>

import {D3GanttChart} from 'jscatalyst'
export default{
  data(){
    return{
        ganttChartData = []
    }
  },
  components:{
    ganttChart: D3GanttChart
  }
}

</script>
```

Note: chart will not render without

```css
style="height:100%"
```

### Properties

#### _**dataModel**_

Type: _Array_

The **D3GanttChart** has default sample data. A more complete example:

```js
ganttChartData = [
  {
    startDate: "Dec 09 2017 00:00:45",
    endDate: "Dec 13 2017 02:36:45",
    taskName: "E Job",
    status: "RUNNING"
  },
  {
    startDate: "Nov 09 2017 06:34:04",
    endDate: "Nov 23 2017 08:49:53",
    taskName: "D Job",
    status: "RUNNING"
  },
  {
    startDate: "Oct 03 2017 03:27:35",
    endDate: "Nov 15 2017 03:58:43",
    taskName: "P Job",
    status: "SUCCEEDED"
  },
  {
    startDate: "Oct 07 2017 03:27:35",
    endDate: "Oct 15 2017 03:58:43",
    taskName: "D Job",
    status: "FAILED"
  },
  {
    startDate: "Oct 09 2017 03:27:35",
    endDate: "Dec 20 2017 03:58:43",
    taskName: "N Job",
    status: "KILLED"
  }
];
```

#### _**dataModel**_ Object Keys:

- **startDate**

  Type: _String_

  String Date with specified date format. Indicates the beginning of the event

- **endDate**

  Type: _String_

  String Date with specified date format. Indicates the end of the event

- **taskName**

  Type: _String_

  Label of the task/event rendred on Y-Axis

- **status**

  Type: _String_

  The Current status of the task. See **taskStatuses** property.

#### _**dateFormat**_

Type: _String_

Allows the developer to determine the desired date format for **dataModel**


#### _**taskStatuses**_

Type: _Object_ / _Array_

Object keys indicate the potential statuses of each task. If connected to css, changes class and style based on different status.

Currently not functional

#### _**actual**_

**No obvious Function**

##### [<--- Back to Top](https://github.com/EikosPartners/jscatalyst/wiki/Gantt-Chart#sections)