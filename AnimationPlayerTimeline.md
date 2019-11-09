### API Reference

[Properties](#asd)
* [timeline.**id**](#asd)  
* [timeline.**startTime**](#asd)  
* [timeline.**endTime**](#asd)  
* [timeline.**duration**](#asd)

[Methods](#asd)
* [timeline.**addElement**](#asd)  
* [timeline.**removeElement**](#asd)  
* [timeline.**removeAllElements**](#asd)  
* [timeline.**getElement**](#asd)  
* [timeline.**getAllElements**](#asd)  
* [timeline.**update**](#asd)  

### Properties
[#](#asd) _(readonly)_ timeline.**id**

Description goes here

Default value: -1  
Type: number 

[#](#asd) timeline.**startTime**

Description goes here

Default value: -1  
Type: number 

[#](#asd) timeline.**endTime**

Description goes here

Default value: -1  
Type: number 

[#](#asd) timeline.**duration**

Description goes here

Default value: -1  
Type: number 

### Methods

[#](#asd) timeline.**addElement(element)**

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

[#](#asd) timeline.**removeElement(id)**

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

[#](#asd) timeline.**removeAllElements()**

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

[#](#asd) timeline.**getElement(id)**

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

[#](#asd) timeline.**getAllElements()**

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

[#](#asd) timeline.**update(elapsedTime)**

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