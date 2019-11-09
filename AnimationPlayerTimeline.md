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

Description goes here

Default value: -1  
Type: number 

<a name="startTime">[#](#startTime)</a> timeline.**startTime**

Description goes here

Default value: -1  
Type: number 

<a name="endTime">[#](#endTime)</a> timeline.**endTime**

Description goes here

Default value: -1  
Type: number 

<a name="duration">[#](#duration)</a> timeline.**duration**

Description goes here

Default value: -1  
Type: number 

### Methods

<a name="addElement">[#](#addElement)</a> timeline.**addElement(element)**

Description goes here

> Note goes here

Parameters

element _(required)_ - describe parameter

Typings

```
addElement(eleemnt: AnimationPlayerElement): void
```

Example

```javascript
// Example goes here
```

<a name="removeElement">[#](#removeElement)</a> timeline.**removeElement(id)**

Description goes here

> Note goes here

Parameters

id _(required)_ - describe parameter

Typings

```
removeElement(id: number): void
```

Example

```javascript
// Example goes here
```

<a name="removeAllElements">[#](#removeAllElements)</a> timeline.**removeAllElements()**

Description goes here

> Note goes here

Typings

```
removeAllElements(): void
```

Example

```javascript
// Example goes here
```

<a name="getElement">[#](#getElement)</a> timeline.**getElement(id)**

Description goes here

> Note goes here

Parameters

id _(required)_ - describe parameter

Typings

```
getElement(id: number): AnimationPlayer | undefined
```

Example

```javascript
// Example goes here
```

<a name="getAllElements">[#](#getAllElements)</a> timeline.**getAllElements()**

Description goes here

> Note goes here

Typings

```
getAllElements(): AnimationPlayerElement[]
```

Example

```javascript
// Example goes here
```

<a name="update">[#](#update)</a> timeline.**update(elapsedTime)**

Description goes here

> Note goes here

Parameters

elapsedTime _(required)_ - describe parameter

Typings

```
update(elapsedTime: number): void
```

Example

```javascript
// Example goes here
```