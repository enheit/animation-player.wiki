### API Reference

[Properties](#properties)
* [timeline.**id**](#id)  
* [timeline.**startTime**](#startTime)  
* [timeline.**endTime**](#endTime)  
* [timeline.**duration**](#durationsd)

[Methods](#methods)
* [timeline.**addElement**](#addElement)  
* [timeline.**removeElement**](#removeElement)  
* [timeline.**removeAllElements**](#removeAllElements)  
* [timeline.**getElement**](#getElement)  
* [timeline.**getAllElements**](#getAllElements)  
* [timeline.**update**](#update)  

### Properties
<a name="id">[#](#id)</a> _(readonly)_ timeline.**id**

A unique identifier of a timeline

Default value: Auto generated integer
Type: number 

<a name="startTime">[#](#startTime)</a> _(readonly)_ timeline.**startTime**

A point in time where first element of the timeline should be mounted

Default value: 0  
Type: number 

<a name="endTime">[#](#endTime)</a> _(readonly)_ timeline.**endTime**

A point in time where last element of the timeline should be unmounted

Default value: 0  
Type: number 

<a name="duration">[#](#duration)</a> _(readonly)_ timeline.**duration**

The range between mount time of the first element and unmount time of the last element on the timeline

Default value: 0  
Type: number 

### Methods

<a name="addElement">[#](#addElement)</a> timeline.**addElement(element)**

Add AnimationPlayerElement to the timeline

Parameters

element _(required)_ - AnimationPlayerElement

Typings

```
addElement(eleemnt: AnimationPlayerElement): void
```

Example

```javascript
const element = new AnimationPlayerElement({
  mountTime: 1000,
  updateStartTime: 1000,
  updateEndTime: 2000,
  unmountTime: 2000,
});

const timeline = new AnimationPlayerTimeline();

timeline.addElement(element);

console.log(timeline.id); // 1
console.log(timeline.startTime); // 1000 ms
console.log(timeline.endTime); // 2000 ms
console.log(timeline.duration); // 3000 ms

```

<a name="removeElement">[#](#removeElement)</a> timeline.**removeElement(id)**

Remove AnimationPleyerElement from the timeline by id

Parameters

id _(required)_ - The id of the AnimationPlayerElement

Typings

```
removeElement(id: number): void
```

Example

```javascript
const element = new AnimationPlayerElement({
  mountTime: 1000,
  updateStartTime: 1000,
  updateEndTime: 2000,
  unmountTime: 2000,
});

const element2 = new AnimationPlayerElement({
  mountTime: 3000,
  updateStartTime: 3000,
  updateEndTime: 4000,
  unmountTime: 4000,
});

const timeline = new AnimationPlayerTimeline();

timeline.addElement(element);
timeline.addElement(element2);

console.log(timeline.id); // 1
console.log(timeline.startTime); // 1000 ms
console.log(timeline.endTime); // 4000 ms
console.log(timeline.duration); // 3000 ms

timeline.removeElement(element.id);

console.log(timeline.id); // 1
console.log(timeline.startTime); // 3000 ms
console.log(timeline.endTime); // 4000 ms
console.log(timeline.duration); // 1000 ms
```

<a name="removeAllElements">[#](#removeAllElements)</a> timeline.**removeAllElements()**

Delete all elements from the timeline

Typings

```
removeAllElements(): void
```

Example

```javascript
const element = new AnimationPlayerElement({
  mountTime: 1000,
  updateStartTime: 1000,
  updateEndTime: 2000,
  unmountTime: 2000,
});

const element2 = new AnimationPlayerElement({
  mountTime: 3000,
  updateStartTime: 3000,
  updateEndTime: 4000,
  unmountTime: 4000,
});

const timeline = new AnimationPlayerTimeline();

timeline.addElement(element);
timeline.addElement(element2);

console.log(timeline.id); // 1
console.log(timeline.startTime); // 1000 ms
console.log(timeline.endTime); // 4000 ms
console.log(timeline.duration); // 3000 ms

timeline.removeAllElements();

console.log(timeline.id); // 1
console.log(timeline.startTime); // 0 ms
console.log(timeline.endTime); // 0 ms
console.log(timeline.duration); // 0 ms
```

<a name="getElement">[#](#getElement)</a> timeline.**getElement(id)**

Get the element from the timeline by element id

Parameters

id _(required)_ - The id of the AnimationPlayerElement

Typings

```
getElement(id: number): AnimationPlayer | undefined
```

Example

```javascript
const element = new AnimationPlayerElement({
  mountTime: 1000,
  updateStartTime: 1000,
  updateEndTime: 2000,
  unmountTime: 2000,
});

const timeline = new AnimationPlayerTimeline();

timeline.addElement(element);

console.log(timeline.getElement(element.id)); // AnimationPlayerElement
console.log(timeline.getElement(2)); // undefined
```

<a name="getAllElements">[#](#getAllElements)</a> timeline.**getAllElements()**

Return the list of all element of the timeline

Typings

```
getAllElements(): AnimationPlayerElement[]
```

Example

```javascript
const element = new AnimationPlayerElement({
  mountTime: 1000,
  updateStartTime: 1000,
  updateEndTime: 2000,
  unmountTime: 2000,
});

const element2 = new AnimationPlayerElement({
  mountTime: 3000,
  updateStartTime: 3000,
  updateEndTime: 4000,
  unmountTime: 4000,
});

const timeline = new AnimationPlayerTimeline();

timeline.addElement(element);
timeline.addElement(element2);

console.log(timeline.getAllElements()); // [AnimationPlayerElement, AnimationPlayerElement] 
```

<a name="update">[#](#update)</a> timeline.**update(elapsedTime)**

Update elements of the timeline

Parameters

elapsedTime _(required)_ - The number that represent how much time has passed (in ms).

Typings

```
update(elapsedTime: number): void
```

Example

```javascript
const element = new AnimationPlayerElement({
  mountTime: 1000,
  updateStartTime: 1000,
  updateEndTime: 2000,
  unmountTime: 2000,
});

const element2 = new AnimationPlayerElement({
  mountTime: 3000,
  updateStartTime: 3000,
  updateEndTime: 4000,
  unmountTime: 4000,
});

const timeline = new AnimationPlayerTimeline();

timeline.addElement(element);
timeline.addElement(element2);

timeline.update(500);
timeline.update(1000); // element onMount, onUpdate
timeline.update(1500); // element onUpdate
timeline.update(2000); // element onUnmount
timeline.update(2500);
timeline.update(3000); // element2 onMount, onUpdate
timeline.update(3500); // element2 onUpdate
timeline.update(4000); // element2 onUnmount
```