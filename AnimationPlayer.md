### API Reference

[Properties](#asd)  
* [player.**defaultSpeed**](#asd)  
* [player.**speed**](#asd)  
* [player.**speedScale**](#asd)  
* [player.**maxSpeed**](#asd)  
* [player.**minSPeed**](#asd)  
* [player.**startTime**](#asd)  
* [player.**endTime**](#asd)  

[Methods](#asd)  
* [player.**play**](#asd)  
* [player.**pause**](#asd)  
* [player.**stop**](#asd)  
* [player.**increaseSpeed**](#asd)  
* [player.**decreaseSpeed**](#asd)  
* [player.**resetSpeed**](#asd)  
* [player.**from**](#asd)  
* [player.**createTimeline**](#asd)  
* [player.**removeTimeline**](#asd)  
* [player.**removeAllTimelines**](#asd)  
* [player.**clearTimeline**](#asd)  
* [player.**createElement**](#asd)  
* [player.**addElement**](#asd)  
* [player.**removeElement**](#asd)  
* [player.**onPlay**](#asd)  
* [player.**onPause**](#asd)  
* [player.**onStop**](#asd)  
* [player.**onFinish**](#asd)  
* [player.**updateTimings**](#asd)  
* [player.**update**](#asd)  

### Properties
[#](#asd) player.**defaultSpeed**

Description goes here

Default value: -1  
Type: number 

[#](#asd) player.**speed**

Description goes here

Default value: -1  
Type: number 

[#](#asd) player.**speedScale**

Description goes here

Default value: -1  
Type: number 

[#](#asd) player.**maxSpeed**

Description goes here

Default value: -1  
Type: number 

[#](#asd) player.**minSpeed**

Description goes here

Default value: -1  
Type: number 

[#](#asd) player.**startTime**

Description goes here

Default value: -1  
Type: number 

[#](#asd) player.**endTime**

Description goes here

Default value: -1  
Type: number 

### Methods

[#](#asd) player.**play()**

Description goes here

> Note goes here

Typings

```
play(): void
```

Example

```javascript
// Example goes here
```

[#](#asd) player.**pause()**

Description goes here

> Note goes here

Typings

```
play(): void
```

Example

```javascript
// Example goes here
```

[#](#asd) player.**stop()**

Description goes here

> Note goes here

Typings

```
stop(): void
```

Example

```javascript
// Example goes here
```

[#](#asd) player.**increaseSpeed()**

Description goes here

> Note goes here

Typings

```
increaseSpeed(): void
```

Example

```javascript
// Example goes here
```

[#](#asd) player.**decreaseSpeed()**

Description goes here

> Note goes here

Typings

```
decreaseSpeed(): void
```

Example

```javascript
// Example goes here
```

[#](#asd) player.**resetSpeed()**

Description goes here

> Note goes here

Typings

```
resetSpeed(): void
```

Example

```javascript
// Example goes here
```

[#](#asd) player.**from(elapsedTime[, isNormalized])**

Description goes here

> Note goes here

Parameters

elapsedTime (required) - Parameter desc goes here
isNormalized (optional) - Parameter desc goes here

Typings

```
from(elapsedTime: number, isNormalized: boolean = true): void
```

Example

```javascript
// Example goes here
```

[#](#asd) player.**createTimeline()**

Description goes here

> Note goes here

Typings

```
createTimeline(): number
```

Example

```javascript
// Example goes here
```

[#](#asd) player.**removeTimeline(id)**

Description goes here

> Note goes here

Parameters

id (optional) - Parameter desc goes here

Typings

```
removeTimeline(id?: number): void
```

Example

```javascript
// Example goes here
```

[#](#asd) player.**removeAllTimelines()**

Description goes here

> Note goes here

Typings

```
removeAllTimelines(): void
```

Example

```javascript
// Example goes here
```

[#](#asd) player.**clearTimeline(id)**

Description goes here

> Note goes here

Parameters

id (optional) - Parameter desc goes here

Typings

```
clearTimeline(id?: number): void
```

Example

```javascript
// Example goes here
```

[#](#asd) player.**createElement(elementConfig[, timelineId])**

Description goes here

> Note goes here

Parameters

elementConfig (required) - Parameter desc goes here
timelineId (optional) - Parameter desc goes here

Typings

```
createElement(eleemntConfig: ElementConfig, timelineId?: number): AnimationPlayerElement
```

Example

```javascript
// Example goes here
```

[#](#asd) player.**addElement(elementConfig[, timelineId])**

Description goes here

> Note goes here

Parameters

elementConfig (required) - Parameter desc goes here
timelineId (optional) - Parameter desc goes here

Typings

```
addElement(eleemntConfig: ElementConfig, timelineId?: number): void
```

Example

```javascript
// Example goes here
```

[#](#asd) player.**removeElement(id[, timelineId])**

Description goes here

> Note goes here

Parameters

id (required) - Parameter desc goes here
timelineId (optional) - Parameter desc goes here

Typings

```
removeElement(id: number, timelineId?: number): void
```

Example

```javascript
// Example goes here
```

[#](#asd) player.**onPlay(callback)**

Description goes here

> Note goes here

Parameters

callback (required) - Parameter desc goes here

Typings

```
onPlay(() => void): void
```

Example

```javascript
// Example goes here
```

[#](#asd) player.**onPause(callback)**

Description goes here

> Note goes here

Parameters

callback (required) - Parameter desc goes here

Typings

```
onPause(() => void): void
```

Example

```javascript
// Example goes here
```

[#](#asd) player.**onStop(callback)**

Description goes here

> Note goes here

Parameters

callback (required) - Parameter desc goes here

Typings

```
onStop(() => void): void
```

Example

```javascript
// Example goes here
```

[#](#asd) player.**onFinish(callback)**

Description goes here

> Note goes here

Parameters

callback (required) - Parameter desc goes here

Typings

```
onFinish(() => void): void
```

Example

```javascript
// Example goes here
```

[#](#asd) player.**updateTimings()**

Description goes here

> Note goes here

Typings

```
updateTimings(): void
```

Example

```javascript
// Example goes here
```

[#](#asd) player.**update()**

Description goes here

> Note goes here

Typings

```
update(): void
```

Example

```javascript
// Example goes here
```