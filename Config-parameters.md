## `name` (_string_)
Name of the state, should be unique, used as id.

***

## `firstFrameIndex` (_integer_ or _string_) [optional]
Index of the first frame in the imagetable. **Indexing starts from 1!**  
If initialised with _string_ (name of the state), firstFrameIndex will be the next frame after the last frame from that state.  
In this case if there are any changes in the imagetable structure, then only the [`framesCount`](https://github.com/Whitebrim/AnimatedSprite/wiki/Config-parameters#framesCount-integer-optional) field of the changed states need to be updated in the json config.

***

## `framesCount` (_integer_) [optional]
How many total frames of animation there are in this animation state. The animation will start with  
the frame number specified by [`firstFrameIndex`](https://github.com/Whitebrim/AnimatedSprite/wiki/Config-parameters#firstframeindex-integer-or-string-optional), and include [_framesCount_] frames in the animation.  
If not provided, this state will have all frames till the end of the imagetable.

***

## `animationStartingFrame` (_integer_) [optional]
Local index of the frame to start animation with. First frame of the state ([`firstFrameIndex`](https://github.com/Whitebrim/AnimatedSprite/wiki/Config-parameters#firstframeindex-integer-or-string-optional) frame) will be indexed as **1**.  
The only one parameter that doesn't use `default` state value when assigned!  
If not provided, will be **1** if [`reverse`](https://github.com/Whitebrim/AnimatedSprite/wiki/Config-parameters#reverse-boolean-optional) is _false_, else will be the last frame.

***

## `reverse` (_boolean_) [optional]
Default value is _false_.  
If _true_ then animation will be animated backwards.  
If [`reverse`](https://github.com/Whitebrim/AnimatedSprite/wiki/Config-parameters#reverse-boolean-optional) = _true_, then it's highly recommended to leave [`animationStartingFrame`](https://github.com/Whitebrim/AnimatedSprite/wiki/Config-parameters#animationstartingframe-integer-optional) blank,  
so the system can assign the last frame index by itself.

***

## `loop` (_boolean_ or _integer_) [optional]
Default value is _true_, _false_ if [`nextAnimation`](https://github.com/Whitebrim/AnimatedSprite/wiki/Config-parameters#nextanimation-string-optional) is provided.  
If _true_, animation will loop endlessly from the last frame to the first  
If _false_, animation will call `:stopAnimation()` function on the last frame  
If initialised with _integer_, animation will call `:stopAnimation()` function after provided amount of finished loops.  
Initialising with _false_ and _1_ gives the same effect.

***

## `yoyo` (_boolean_) [optional]
Default value is _false_.  
If _true_, the animation will be played in ping-pong style: _1-2-3-2-1-2-3-2-1_.  
Finished loops are counted the same way when 'yoyo' is set to _true_.  
For example an animation with 4 frames, set to loop 2 times would animate _1-2-3-4-3-2-1_ before calling `:stopAnimation()`.

***

## `tickStep` (_number_) [optional]
Default value is _1_.  
Speed of the animation, larger value -> slower animation.  
Amount of frames (fps) between changing sprites.  
1 = update every frame.

***

## `frameStep` (_integer_) [optional]
Default value is _1_.  
Amount of frames to skip between animation updates.  
If you want to draw only every second image from your imagetable, set [`frameStep`](https://github.com/Whitebrim/AnimatedSprite/wiki/Config-parameters#framestep-integer-optional) to 2.

***

## `flip` (_0_ or _1_ or _2_ or _3_) [optional]
Default value is 0 (unflipped).  
Flips images to draw along the axes.  
0 = `playdate.geometry.kUnflipped`  
1 = `playdate.geometry.kFlippedX`  
2 = `playdate.geometry.kFlippedY`  
3 = `playdate.geometry.kFlippedXY`

***

## `xScale`, `yScale` (_number_) [optional]
Default value is _1_.  
Scale for horizontal, vertical axis.

***

## `nextAnimation` (_string_) [optional]
Default value is _nil_.  
Name of the existing animation state to switch to automatically after this animation ends.  
If `nextAnimation` is set and [`loop`](https://github.com/Whitebrim/AnimatedSprite/wiki/Config-parameters#loop-boolean-or-integer-optional) is not set, then [`loop`](https://github.com/Whitebrim/AnimatedSprite/wiki/Config-parameters#loop-boolean-or-integer-optional) will be set to _false_ by default.  
If `nextAnimation` is not provided and [`loop`](https://github.com/Whitebrim/AnimatedSprite/wiki/Config-parameters#loop-boolean-or-integer-optional) is not endless then after animation ends `:stopAnimation()` will be called.

***

## `frames` (_table of integers_) [optional]
If you provide the table with indexes then the animation will draw frames of these indexes.  
Useful for cases when you need to build a state with frames that are not sequential.  
If set, [`firstFrameIndex`](https://github.com/Whitebrim/AnimatedSprite/wiki/Config-parameters#firstframeindex-integer-or-string-optional) and [`framesCount`](https://github.com/Whitebrim/AnimatedSprite/wiki/Config-parameters#framesCount-integer-optional) will use the [`frames`](https://github.com/Whitebrim/AnimatedSprite/wiki/Config-parameters#frames-table-of-integers-optional) table, not the original imagetable for indexing.
***
<br>

# Events
See [example_3B](https://github.com/Whitebrim/AnimatedSprite/wiki/Examples#example_3B).  
All events receive an AnimatedSprite instance (self) as first argument.

***

## `onFrameChangedEvent(self)`
The event that will be triggered when the animation transitions to the next frame.  
Guaranteed to be called before [`onLoopFinishedEvent`](https://github.com/Whitebrim/AnimatedSprite/wiki/Config-parameters#onloopfinishedeventself).

***

## `onLoopFinishedEvent(self)`
The event that will be triggered every time when the animation enters the loop's last frame.  
Guaranteed to be called after [`onFrameChangedEvent`](https://github.com/Whitebrim/AnimatedSprite/wiki/Config-parameters#onframechangedeventself).

***

## `onAnimationEndEvent(self)`
The event that will be raised when this animation state is over.  
If this animation has [`nextAnimation`](https://github.com/Whitebrim/AnimatedSprite/wiki/Config-parameters#nextanimation-string-optional) set, next will be called [`onStateChangedEvent`](https://github.com/Whitebrim/AnimatedSprite/wiki/Config-parameters#onstatechangedeventself) event from the next animation.  
Guaranteed to be called after [`onLoopFinishedEvent`](https://github.com/Whitebrim/AnimatedSprite/wiki/Config-parameters#onloopfinishedeventself).

***

## `onStateChangedEvent(self)`
The event that will be triggered after the animation state changes. It indicates that this state is about to start playing. Called before the first onFrameChanged event.  
Guaranteed to be called after [`onAnimationEndEvent`](https://github.com/Whitebrim/AnimatedSprite/wiki/Config-parameters#onanimationendeventself).