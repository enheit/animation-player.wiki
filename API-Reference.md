# API Reference
1. [AnimationPlayer](#AnimationPlayer)
2. [AnimationPlayerTimeline](#AnimationPlayerTimeline)
3. [AnimationPlayerElement](#AnimationPlayerElement)

## [AnimationPlayer](https://github.com/enheit/animation-player/wiki/AnimationPlayer)

* defaultSpeed  
* speed  
* speedScale  
* maxSpeed  
* minSPeed  
* startTime  
* endTime  
* play  
* pause  
* stop  
* increaseSpeed  
* decreaseSpeed  
* resetSpeed  
* from  
* createTimeline  
* removeTimeline  
* removeAllTimelines  
* clearTimeline  
* createElement  
* addElement  
* removeElement  
* onPlay  
* onPause  
* onStop  
* onFinish  
* updateTimings  
* update  

## [AnimationPlayerTimeline](https://github.com/enheit/animation-player/wiki/AnimationPlayerTimeline)

[Properties](https://github.com/enheit/animation-player/wiki/AnimationPlayerTimeline#properties)
* [timeline.**id**](https://github.com/enheit/animation-player/wiki/AnimationPlayerTimeline#id)  
* [timeline.**startTime**](https://github.com/enheit/animation-player/wiki/AnimationPlayerTimeline#startTime)  
* [timeline.**endTime**](https://github.com/enheit/animation-player/wiki/AnimationPlayerTimeline#endTime)  
* [timeline.**duration**](https://github.com/enheit/animation-player/wiki/AnimationPlayerTimeline#durationsd)

[Methods](https://github.com/enheit/animation-player/wiki/AnimationPlayerTimeline#methods)
* [timeline.**addElement**](https://github.com/enheit/animation-player/wiki/AnimationPlayerTimeline#addElement)  
* [timeline.**removeElement**](https://github.com/enheit/animation-player/wiki/AnimationPlayerTimeline#removeElement)  
* [timeline.**removeAllElements**](https://github.com/enheit/animation-player/wiki/AnimationPlayerTimeline#removeAllElements)  
* [timeline.**getElement**](https://github.com/enheit/animation-player/wiki/AnimationPlayerTimeline#getElement)  
* [timeline.**getAllElements**](https://github.com/enheit/animation-player/wiki/AnimationPlayerTimeline#getAllElements)  
* [timeline.**update**](https://github.com/enheit/animation-player/wiki/AnimationPlayerTimeline#update)  

## [AnimationPlayerElement](https://github.com/enheit/animation-player/wiki/AnimationPlayerElement)

[Properties](https://github.com/enheit/animation-player/wiki/AnimationPlayerElement#properties)  
* [element.**id**](https://github.com/enheit/animation-player/wiki/AnimationPlayerElement#id)  
* [element.**mountTime**](https://github.com/enheit/animation-player/wiki/AnimationPlayerElement#mountTime)  
* [element.**unmountTime**](https://github.com/enheit/animation-player/wiki/AnimationPlayerElement#unmountTime)  
* [element.**updateStartTime**](https://github.com/enheit/animation-player/wiki/AnimationPlayerElement#updateStartTime)  
* [element.**updateEndTime**](https://github.com/enheit/animation-player/wiki/AnimationPlayerElement#updateEndTime)  
* [element.**duration**](https://github.com/enheit/animation-player/wiki/AnimationPlayerElement#duration)  

[Methods](https://github.com/enheit/animation-player/wiki/AnimationPlayerElement#methods)  
* [element.**onMount**](https://github.com/enheit/animation-player/wiki/AnimationPlayerElement#onMount)  
* [element.**onUnmount**](https://github.com/enheit/animation-player/wiki/AnimationPlayerElement#onUnmount)  
* [element.**onUpdate**](https://github.com/enheit/animation-player/wiki/AnimationPlayerElement#onUpdate)  
* [element.**onBeforeUpdate**](https://github.com/enheit/animation-player/wiki/AnimationPlayerElement#onBeforeUpdate)  
* [element.**onAftetrUpdate**](https://github.com/enheit/animation-player/wiki/AnimationPlayerElement#onAftetrUpdate)  
* [element.**update**](https://github.com/enheit/animation-player/wiki/AnimationPlayerElement#update)  