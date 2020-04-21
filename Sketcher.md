Sketcher is a side subproject created to visualize scenes. It takes a scene, runs the [[placement finder|Placement-Finder]] several times, then selects the “best” variant and plots it using [matplotlib](https://matplotlib.org).

To use the sketcher, write
```python
from sandbox.sketcher import sketch

# create your scene here

sketch(scene)
```

The sketcher is quite weak at the moment, it does not render circles, and automatically decides which segments of straight lines to render. It does not support any colours, styles, etc. Maybe the project will be improved in the future (see [[possible features|#possible-sketcher-features-]] below). Currently, it is considered as a sample, not as a user-friendly app.

There are few samples of sketching, see scripts `sketch_*.py` in [python](https://github.com/geometer/sandbox/tree/master/python) folder.

### Possible sketcher features:

* Improve scene creator and the sketcher to make it possible to set element properties like line type (segment, half-line, line), styles, colours, etc.
* Implement a beautifier for placements, that creates a “good looking” scene
* Implement an algorithm that takes an incorrect placement (that does not meet the constraints), and creates a correct one that is as close to the given one as possible