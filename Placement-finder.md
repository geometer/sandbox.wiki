- [What the placement finder is](#what-the-placement-finder-is)
- [Quickstart](#quickstart)
- [How the finder works](#how-the-finder-works)
  * [Scene types](#scene-types)
  * [Example: equialteral triangle](#example--equialteral-triangle)
  * [Which scene type is better?](#which-scene-type-is-better-)
- [API details](#api-details)

## What the placement finder is

Placement finder takes a scene description and generates a placement on the plane, i.e. a map `point -> (x, y)` that satisfies all the scene constraints.

## Quickstart

To use the finder, write
```python
from sandbox import iterative_placement

# your scene creation code here

placement = iterative_placement(scene)

pointA = scene.get('A')
loc = placement.location(pointA)
print('A (%s %s)' % (loc.x, loc.y))
```

The process is not necessary iterative, as described below. Despite the method name.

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

For this scene, the finder generates arbitrary coordinates for `A` and `B`, then arbitrarily selects one of the intersection points. That's all. The operations are always the same.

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

### Which scene type is better?

The answer depends on whatever you do. If the main goal is to sketch the scene, the placement is an important part, and for the simpler scene, the finder works quicker. There is no visible difference for the equilateral triangle sample as it is quite small. For scenes with more elements, the difference might be significant.

On the other hand, if you do not run the placement, but want to get a clear proof of some theorem, the compound scene works a little bit better. At least it does not explain that “the triangle is equilateral because the circles have the same radius, etc.”.

Fortunately, there is a combined way that works well for both goals. Here it is:
```python
A = scene.free_point(label='A')
B = scene.free_point(label='B')
circle0 = A.circle_through(B, layer='invisible')
circle1 = B.circle_through(A, layer='invisible')
C = circle0.intersection_point(circle1, label='C')
triangle = Scene.Triangle((A, B, C))
scene.equilateral_constraint(triangle, comment=LazyComment('Given: %s is equilateral', triangle))
```

The constraint satisfies automatically, but it is used in proofs and makes reasons more readable.

## API details

The main method declared as
```python
iterative_placement(scene, \
                    max_attempts=10000, \
                    max_iterations=400, \
                    print_progress=False)
```

It returns an object of type `Placement` (or `None`, if placement is not found). The object contains some useful methods:

```python
location(point)                    # pair (x, y)
length(vector)                     # length of the given vector
length2(vector)                    # square of the length
scalar_product(vector0, vector1)   # scalar product of the vectors
vector_product(vector0, vector1)   # signed length of the vector product
angle(angle)                       # value of the angle in radians, from 0 to π
```


