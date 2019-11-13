### API Reference

[Properties](#properties)  
* [player.**defaultSpeed**](#defaultSpeed)  
* [player.**speed**](#speed)  
* [player.**speedScale**](#speedScale)  
* [player.**maxSpeed**](#maxSpeed)  
* [player.**minSpeed**](#minSPeed)  
* [player.**startTime**](#startTime)  
* [player.**endTime**](#endTime)  

[Methods](#methods)  
* [player.**play**](#play)  
* [player.**pause**](#pause)  
* [player.**stop**](#stop)  
* [player.**increaseSpeed**](#increaseSpeed)  
* [player.**decreaseSpeed**](#decreaseSpeed)  
* [player.**resetSpeed**](#resetSpeed)  
* [player.**from**](#from)  
* [player.**createTimeline**](#createTimeline)  
* [player.**removeTimeline**](#removeTimeline)  
* [player.**removeAllTimelines**](#removeAllTimelines)  
* [player.**clearTimeline**](#clearTimeline)  
* [player.**createElement**](#createElement)  
* [player.**addElement**](#addElement)  
* [player.**removeElement**](#removeElement)  
* [player.**onPlay**](#onPlay)  
* [player.**onPause**](#onPause)  
* [player.**onStop**](#onStop)  
* [player.**onFinish**](#onFinish)  
* [player.**updateTimings**](#updateTimings)  
* [player.**update**](#update)  

### Properties
<a name="defaultSpeed">[#](#defaultSpeed)</a> player.**defaultSpeed**

The initial value of playback speed. 

Default value: 1  
Type: number 

<a name="speed">[#](#speed)</a> player.**speed**

Current animation playback speed

Default value: 1  
Type: number 

<a name="speedScale">[#](#speedScale)</a> player.**speedScale**

The step of speed scaling

Default value: 1.1  
Type: number 

<a name="maxSpeed">[#](#maxSpeed)</a> player.**maxSpeed**

The top speed boundary

Default value: 1  
Type: number 

<a name="minSpeed">[#](#minSpeed)</a> player.**minSpeed**

The bottom speed boundary

Default value: 0.1  
Type: number 

<a name="startTime">[#](#startTime)</a> _(readonly)_ player.**startTime**

Time point when animation should start. Should always be `0`.

Default value: 0  
Type: number 

<a name="endTime">[#](#endTime)</a> _(readonly)_ player.**endTime**

Time point which refers to the `unmountTime` of the last element on the timeline.

Default value: 0  
Type: number 

### Methods

<a name="play">[#](#play)</a> player.**play()**

Start the animation player

Typings

```
play(): void
```

Example

```javascript
const player = new AnimationPlayer();

player.play();
```

<a name="pause">[#](#pause)</a> player.**pause()**

Pause the animation

Typings

```
play(): void
```

Example

```javascript
const player = new AnimationPlayer();

player.play();
console.log(player.isPlaying); // true

player.pause();
console.log(player.isPlaying); // false

```

<a name="stop">[#](#stop)</a> player.**stop()**

Pause animation and move to the beginning

Typings

```
stop(): void
```

Example

```javascript
const player = new AnimationPlayer();

player.createElement({ mountTime: 0, updateStartTime: 0, updateEndTime: 1000, unmountTime: 1000 });

console.log(player.progress); // 0

player.play();
// 0.1 sec
console.log(player.progress); // 0.1

player.stop();
console.log(player.progress); // 0
```

<a name="increaseSpeed">[#](#increaseSpeed)</a> player.**increaseSpeed()**

Increase playback speed by [`speedScale`](#speedScale).

> If [`speed`](#speed) is equal to the [`maxSpeed`](#maxSpeed) then [`increaseSpeed`](#increaseSpeed) has no effect

Typings

```
increaseSpeed(): void
```

Example

```javascript
const player = new AnimationPlayer();

// Set the new max speed boundary
player.maxSpeed = 2;

console.log(player.speed); // 1
console.log(player.speedScale); // 1.1

player.increaseSpeed();
console.log(player.speed); // 1.1

player.increaseSpeed();
console.log(player.speed); // 1.2100000000000002
```

<a name="decreaseSpeed">[#](#decreaseSpeed)</a> player.**decreaseSpeed()**

Increase playback speed by [`speedScale`](#speedScale).

> If [`speed`](#speed) is equal to the [`minSpeed`](#minSpeed) then [`decreaseSpeed`](#decreaseSpeed) has no effect

Typings

```
decreaseSpeed(): void
```

Example

```javascript
const player = new AnimationPlayer();

console.log(player.speed); // 1
console.log(player.speedScale); // 1.1

player.decreaseSpeed();
console.log(player.speed); // 0.9090909090909091

player.decreaseSpeed();
console.log(player.speed); // 0.8264462809917354
```

<a name="resetSpeed">[#](#resetSpeed)</a> player.**resetSpeed()**

Reset speed to the initial value

Typings

```
resetSpeed(): void
```

Example

```javascript
const player = new AnimationPlayer();

console.log(player.speed); // 1
console.log(player.speedScale); // 1.1
console.log(player.defaultSpeed); // 1

player.decreaseSpeed();
console.log(player.speed); // 0.9090909090909091

player.decreaseSpeed();
console.log(player.speed); // 0.8264462809917354

player.resetSpeed();
console.log(player.speed); // 1

```

<a name="from">[#](#from)</a> player.**from(elapsedTime[, isNormalized])**

Rewinds the player to a specific point on the timeline. 

> If you call this method during animation the scene will be paused

Parameters

elapsedTime (required) - The time passed from the beginning of the animation. Either [0, 1] or [`player.startTime`, `player.endTime`]. By default it accepts [0, 1].  
isNormalized (optional) - If the value is set to `true` than `elapsedTime` should be in range between [0, 1], otherwise `elapsedTime` is a value between `player.startTime` and `player.endTime`. By default `isNormalized` is set to `true`.

Typings

```
from(elapsedTime: number, isNormalized: boolean = true): void
```

Example

```javascript
const player = new AnimationPlayer();

player.createElement({ mountTime: 0, updateStartTime: 0, updateEndTime: 1000, unmountTime: 1000 });

console.log(player.progress); // 0

player.from(0.3);
console.log(player.progress); // 0.3
console.log(player.elapsedTime); // 300 ms

player.from(600, false);
console.log(player.progress); // 0.6
console.log(player.elapsedTime); // 600 ms
```

<a name="createTimeline">[#](#createTimeline)</a> player.**createTimeline()**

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

<a name="removeTimeline">[#](#removeTimeline)</a> player.**removeTimeline(id)**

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

<a name="removeAllTimelines">[#](#removeAllTimelines)</a> player.**removeAllTimelines()**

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

<a name="clearTimeline">[#](#clearTimeline)</a> player.**clearTimeline(id)**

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

<a name="createElement">[#](#createElement)</a> player.**createElement(elementConfig[, timelineId])**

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

<a name="addElement">[#](#addElement)</a> player.**addElement(elementConfig[, timelineId])**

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

<a name="removeElement">[#](#removeElement)</a> player.**removeElement(id[, timelineId])**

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

<a name="onPlay">[#](#onPlay)</a> player.**onPlay(callback)**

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

<a name="onPause">[#](#onPause)</a> player.**onPause(callback)**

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

<a name="onStop">[#](#onStop)</a> player.**onStop(callback)**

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

<a name="onFinish">[#](#onFinish)</a> player.**onFinish(callback)**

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

<a name="updateTimings">[#](#updateTimings)</a> player.**updateTimings()**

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

<a name="update">[#](#update)</a> player.**update()**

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