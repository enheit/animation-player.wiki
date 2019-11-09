### API Reference
[Properties](#asd)
* [element.**id**](#asd)
* [element.**mountTime**](#asd)
* [element.**unmountTime**](#asd)
* [element.**updateStartTime**](#asd)
* [element.**updateEndTime**](#asd)
* [element.**duration**](#asd)

[Methods](#asd)
* [element.**onMount**](#asd)
* [element.**onUnmount**](#asd)
* [element.**onUpdate**](#asd)
* [element.**onBeforeUpdate**](#asd)
* [element.**onAftetrUpdate**](#asd)
* [element.**update**](#asd)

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

> Note that callback function will not be triggered if you do not register it

Parameters

callback _(required)_ - is a function that will be called every time the element should receive updates (between `updateStartTime` and `updateEndTime`)

Typings

```
onUpdate((progress: number) => void): void
```

Example

```javascript
// Create config file for AnimationPlayerElement
const config = {
  mountTime: 1000,
  updateStartTime: 2000, // The moment when element should start to receive updates 
  updateEndTime: 3000, //  The moment when element should stop to receive updates
  unmountTime: 4000,
};

// Create AnimationPlayerElement
const element = AnimationPlayerElement(config);

// Register onUpdate callback and provide a callback function
element.onUpdate((progress) => {
   console.log('The element has updated!', progress);
});

// Start to update element
// Note: The update function receives elapsed seconds as argument in milliseconds.
element.update(1000);

// At this point of time the element start to receive updates
element.update(2000); // trigger onUpdate callback (progress === 0)
element.update(2100); // trigger onUpdate callback (progress === 0.1)
element.update(2200); // trigger onUpdate callback (progress === 0.2)
element.update(2300); // trigger onUpdate callback (progress === 0.3)
element.update(2400); // trigger onUpdate callback (progress === 0.4)
element.update(2500); // trigger onUpdate callback (progress === 0.5)
element.update(2600); // trigger onUpdate callback (progress === 0.6)
element.update(2700); // trigger onUpdate callback (progress === 0.7)
element.update(2800); // trigger onUpdate callback (progress === 0.8)
element.update(2900); // trigger onUpdate callback (progress === 0.9)
element.update(3000); // trigger onUpdate callback (progress === 1)
// After 3000 seconds the element should stop receiving updates

element.update(4000);

```

[#](#asd) element.**onBeforeUpdate(callback)**

Is a lifecycle hook that will trigger callback function when element is before update time and after mount time.

[#](#asd) element.**onAfterUpdate(callback)**

Is a lifecycle hook that will trigger callback function when element is after update time and before unmount time.

[#](#asd) element.**update(elapsedTime)**

Is a method that should update element
