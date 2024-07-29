Examples of files for `az iot ops asset create`, `az iot ops asset data-point import`, and `az iot ops asset event import`. Note that portal-friendly csv just refers to a csv file that should be accepted by the portal.

# Data-point file examples:

The following excerpts will create the same two data-points.

## csv:
```csv
Data Source,Name,Queue Size,Observability Mode,Sampling Interval Milliseconds,Capability Id
NodeID1,myTagName1,2,counter,10,myTagId
NodeID2,,,none,,
```

## portal-friendly csv:
```csv
NodeID,TagName,QueueSize,ObservabilityMode,Sampling Interval Milliseconds
NodeID1,myTagName1,2,counter,10
NodeID2,,1,none,500
```

## json:
```json
[
  {
    "capabilityId": "myTagId",
    "dataPointConfiguration": "{\"samplingInterval\": 10, \"queueSize\": 2}",
    "dataSource": "NodeID1",
    "name": "myTagName1",
    "observabilityMode": "counter"
  },
  {
    "dataPointConfiguration": "{}",
    "dataSource": "NodeID2",
    "observabilityMode": "none"
  }
]
```

## yaml:
```yaml
- capabilityId: myTagId
  dataPointConfiguration: '{"samplingInterval": 10, "queueSize": 2}'
  dataSource: NodeID1
  name: myTagName1
  observabilityMode: counter
- dataPointConfiguration: '{}'
  dataSource: NodeID2
  observabilityMode: none
```


# Event file examples:

The following excerpts will create the same two events.

## csv
```csv
Event Notifier,Name,Queue Size,Observability Mode,Sampling Interval Milliseconds,Capability Id
myEventID1,myEventName1,3,log,,myEventName1
myEventId2,,,none,,
```

## portal-friendly csv
```csv
EventNotifier,EventName,QueueSize,ObservabilityMode
myEventID1,myEventName1,3,log
myEventId2,,1,none
```

## json
```json
[
  {
    "capabilityId": "myEventName1",
    "eventConfiguration": "{\"queueSize\": 3}",
    "eventNotifier": "myEventID1",
    "name": "myEventName1",
    "observabilityMode": "log"
  },
  {
    "eventConfiguration": "{}",
    "eventNotifier": "myEventId2",
    "observabilityMode": "none"
  }
]
```

## yaml
```yaml
- capabilityId: myEventName1
  eventConfiguration: '{"queueSize": 3}'
  eventNotifier: myEventID1
  name: myEventName1
  observabilityMode: log
- eventConfiguration: '{}'
  eventNotifier: myEventId2
  observabilityMode: none
```




