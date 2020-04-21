Sketcher is a side subproject created to visualize scenes. It takes a scene, runs the [[placement finder|Placement-Finder]] several times, then selects the “best” variant and plots it using [matplotlib](https://matplotlib.org).

To use the sketcher, write
```python
from sandbox.sketcher import sketch

# create your scene here

sketch(scene)
```

There are few samples of sketching, see scripts `sketch_*.py` in the [python](https://github.com/geometer/sandbox/tree/master/python) folder.