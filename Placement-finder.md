Placement finder is an app that takes a scene description and generates a placement on the plane, i.e. a map `point -> (x, y)` that satisfies all the scene constraints.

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

Another one uses constraints:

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
