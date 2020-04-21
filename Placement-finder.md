Placement finder is an app that takes a scene description and generates a placement on the plane, i.e. a map `point -> (x, y)` that satisfies all the scene constraints.

## Quickstart

To use the finder, write
```python
from sandbox import iterative_placement

placement = iterative_placement(scene)
```

The process is not necessary iterative, as described below.

## How the finder works

### Scene types

There are two types of scenes:
1. simple, that consists of constructions only
2. compound, that consists of constructions and constraints

### Example: equialteral triangle

An equilateral triangle can be described in two ways. The first one uses constructions only:

```python
A = scene.free_point(label='A')
B = scene.free_point(label='B')
circle0 = A.circle_through(B)
circle1 = B.circle_through(A)
C = circle0.intersection_point(circle1, label='C')
```

For this scene, the finder generates arbitrary coordinates for `A` and `B`, then arbitrary selects one of the intersection points. That's all. The operations are always the same.

Another one uses constraints as well:

```python
A = scene.free_point(label='A')
B = scene.free_point(label='B')
C = scene.free_point(label='C')
AB = A.segment(B)
AC = A.segment(C)
BC = B.segment(C)
AB.congruent_constraint(AC)
AB.congruent_constraint(BC)
```

In this case, the finder generates three arbitrary points on the plane and then iteratively moves them, to meet the constraints. The number of operations is different from run to run.

Moreover, for complicated scenes, the iteration process might fall. The finder starts again and again until the placement is found, or until it reaches the max number of attempts.

## Parameters

The main method declared as
```python
iterative_placement(scene, \
                    max_attempts=10000, \
                    max_iterations=400, \
                    print_progress=False)
```
