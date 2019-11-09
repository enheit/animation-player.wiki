### Properties

[#](#id) _(readonly)_ element.**id**

Is a unique identifier of an element.

[#](#asd) element.**mountTime**

A point in time when element should be added to the timeline

[#](#asd) element.**unmountTime**

A point in time when element should be removed from the timeline
    
[#](#asd) element.**updateStartTime**

A point in time when element should start to receive updates


[#](#asd) element.**updateEndTime**

A point in time when element should stop to receive updates

[#](#asd) element.**duration**

The range between [`element.mountTime`](#asd) and [`element.unmountTime`](#asd)
 

### Methods

[#](#asd) element.**onMount(callback)**

Is a lifecycle hook that will trigger callback function when element should be mounted to the timeline

[#](#asd) element.**onUnmount(callback)**

Is a lifecycle hook that will trigger callback function when element should be removed from the timeline

[#](#asd) element.**onUpdate(callback)**

Is a lifecycle hook that will trigger callback function when element is within update range time.

[#](#asd) element.**onBeforeUpdate(callback)**

Is a lifecycle hook that will trigger callback function when element is before update time and after mount time.

[#](#asd) element.**onAfterUpdate(callback)**

Is a lifecycle hook that will trigger callback function when element is after update time and before unmount time.

[#](#asd) element.**update(elapsedTime)**

Is a method that should update element
