# Trigger Warning
When `jQuery` is not available, or you're not using `Node`, `Util` provides a very simple `EventSystem` with the `on` `off` `trigger` (or `emit`) syntax. `EventSystem` is made to be extended as a base class, although it could be used as a standalone object with an extra bit of typing.

### Example
```js
class Alarms extends EventSystem {
 
    constructor(){
       super();
       this.inAlarm = false;
       return this;
    }

    setAlarmState(state){
       this.inAlarm = state;
       this.trigger('alarmStateChange', state);
       // or this.emit('alarmStateChange', state);
    }
}
```
Events are useless without listeners
```js
var alarms = new Alarms();
alarms.on('alarmStateChange', function(e){
    console.log("Alarm state is " + e);
});
```

## Removing Listeners
For now, removing listeners (`off`) is only supported for named (non-anonmyous) functions. In the future, namespaced events will be implemented.

```js
var alarms = new Alarms();

function Alarm_alarmStateChange(e){
    console.log("Alarm state is " + e);
}
alarms.on('alarmStateChange', Alarm_alarmStateChange);
alarms.off('alarmStateChange', Alarm_alarmStateChange);
```