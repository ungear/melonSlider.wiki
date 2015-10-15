#Options

| name | type | default | description |
|------------------------|:-------:|:----------:|--------------------------------------------------------------------------------------------|
| containerId | string |  | An identifier of `div` contained images |
| rightButtonId | string |  | An identifier of element. A mouse click on this element will cause change slides forward |
| leftButtonId | string |  | An identifier of element. A mouse click on this element will cause change slides backward |
| speed | number | 1000 | Movement speed of parts of an image in pixels per second |
| cutMode | string | brokenLine | Set the type of a border between image parts. Possible values: brokenLine, curves, userCut |
| brokenLinePointNumber | number | 4 | Number of points on the broken line |
| brokenLineMinDistance | number | 50 | The minimum distance between the middle of the image and the broken line point |
| brokenLineMaxDistance | number | 100 | The maximum distance between the middle of the image and the broken line point |
| curvesPiecesNumber | number | 3 | Number of parts of the curve. |
| curveVertexMinDistance | number | 100 | The minimum distance between the middle of the image and the vertex of the curve |
| curveVertexMaxDistance | number | 150 | The maximum distance between the middle of the image and the vertex of the curve |
| userCut | object |  |An object with fields `path`, `minX`, `maxX`. It is required, if you set `cutMode: userCut`  |
| autoSlide | boolean | false | Change slides automatically or not |
| autoSlideDelay | number | 1000 | Delay time for autoSlide in milliseconds |
| animationType | string | requestAnimationFrame | There are two ways to animate movement of parts of an image: requestAnimationFrame and cssTransition  |
| cssAnimationTimingFunction | string | linear | If you set `animationType:cssTransition` you may specify `transition-timing-function` property. See [here](http://www.w3schools.com/cssref/css3_pr_transition-timing-function.asp 'w3c')|
