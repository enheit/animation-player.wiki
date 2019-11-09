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

> Note that callback function will not be triggered if you do not register it

Parameters

callback _(required)_ - is a function that will be called when element should be added to the timeline

Typings

```
onMount(() => void): void
```

Example

```javascript
// Create config file for AnimationPlayerElement
const config = {
  mountTime: 1000, // The moment when element should be added to the timeline
  updateStartTime: 2000,
  updateEndTime: 3000,
  unmountTime: 4000,
};

// Create AnimationPlayerElement
const element = AnimationPlayerElement(config);

// Register onMount callback and provide a callback function
element.onMount(() => {
   console.log('The element has mounted!');
});

// Start to update element
// Note: The update function receives elapsed seconds as argument in milliseconds.
element.update(500);
element.update(900);
element.update(1000); // At this point of time onMount will fire registered callback

```

[#](#asd) element.**onUnmount(callback)**

Is a lifecycle hook that will trigger callback function when element should be removed from the timeline

> Note that callback function will not be triggered if you do not register it

Parameters

callback _(required)_ - is a function that will be called when element should be removed from the timeline

Typings

```
onUnmount(() => void): void
```

Example

```javascript
// Create config file for AnimationPlayerElement
const config = {
  mountTime: 1000,
  updateStartTime: 2000,
  updateEndTime: 3000,
  unmountTime: 4000, // The moment when element should be removed from the timeline
};

// Create AnimationPlayerElement
const element = AnimationPlayerElement(config);

// Register onUnmount callback and provide a callback function
element.onUnmount(() => {
   console.log('The element has unmounted!');
});

// Start to update element
// Note: The update function receives elapsed seconds as argument in milliseconds.
element.update(100);
element.update(2500);
element.update(4000); // At this point of time onUnmount will fire registered callback

```

[#](#asd) element.**onUpdate(callback)**

Is a lifecycle hook that will trigger callback function when element is within update range time.

[#](#asd) element.**onBeforeUpdate(callback)**

Is a lifecycle hook that will trigger callback function when element is before update time and after mount time.

[#](#asd) element.**onAfterUpdate(callback)**

Is a lifecycle hook that will trigger callback function when element is after update time and before unmount time.

[#](#asd) element.**update(elapsedTime)**

Is a method that should update element
