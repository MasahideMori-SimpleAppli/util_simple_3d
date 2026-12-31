---
name: util-simple-3d-geometry
description: "Create 3D geometry (tile, cube, circle, cone, pillar, sphere, capsule), coordinate axes, floor meshes, and preset materials as Sp3dObj using the util_simple_3d Dart/Flutter package. Use when code imports util_simple_3d or uses UtilSp3dGeometry, UtilSp3dCommonParts, FSp3dMaterial, UtilBezier, VRange, or IntVRange, or when a primitive shape is needed for simple_3d or simple_3d_renderer."
license: MIT
metadata:
  version: "12.0.9"
---

# util-simple-3d-geometry

`util_simple_3d` generates `Sp3dObj` (package `simple_3d`) for primitive shapes. Import both packages. To display the result, use `simple_3d_renderer`.

```dart
import 'package:simple_3d/simple_3d.dart';
import 'package:util_simple_3d/util_simple_3d.dart';

final Sp3dObj cube = UtilSp3dGeometry.cube(100, 100, 100, 1, 1, 1,
    material: FSp3dMaterial.green.deepCopy())
  ..move(Sp3dV3D(0, 0, -50)) // Center it on the origin.
  ..rotate(Sp3dV3D(1, 1, 0).nor(), 30 * Sp3dConstantValues.toRadian);
```

## Guidelines

- **Always pass a copied material**: write `material: FSp3dMaterial.red.deepCopy()`. If `material` is omitted, every shape shares the same `FSp3dMaterial.grey` instance, so changing `obj.materials[0].strokeColor` changes all of them. To replace it later, assign a copy: `obj.materials[0] = FSp3dMaterial.grey.deepCopy()`.
- **Check the origin of the shape**: only `tile`, `circle`, and `sphere` are centered on the origin. See the table below.
- **Transform with `Sp3dObj`**: use `move`, `rotate`, `rotateInPlace`, and `resize`. Rotation axes must be normalized (`nor()`).
- **Angles**: `theta`, `wTheta`, and `hTheta` are in degrees. The rotation methods of `Sp3dObj` use radians, so multiply by `Sp3dConstantValues.toRadian`.
- **Keep the split counts small**: a cube split into n parts is made of n closed boxes, including the inner faces. `cube(w, h, d, 1, 1, 1)` has 6 faces, but `4, 4, 4` has 384.
- **Changing a part of the color**: add a material and set `materialIndex` of the face, for example `obj.fragments[0].faces[0].materialIndex = 1`.

## UtilSp3dGeometry

| Method | Range of the generated shape |
|---|---|
| `tile(w, h, wSplit, hSplit)` | centered on the origin, on the xy plane, facing +z |
| `cube(w, h, d, wSplit, hSplit, dSplit)` | x and y are centered, z is from 0 to `d` |
| `circle(r, {fragments = 8, theta = 360})` | centered on the origin, on the xy plane, facing +z |
| `cone(r, h, {fragments = 8, theta = 360, isClosedBottom = true, isClosedSide = true})` | the base is at z = 0, the apex is at z = `h` |
| `pillar(rTop, rBottom, h, {fragments = 8, theta = 360, isClosedBottom = true, isClosedTop = true, isClosedSide = true})` | the bottom is at z = 0, the top is at z = `h` |
| `sphere(r, {xFragments = 8, yFragments = 8, wTheta = 360, hTheta = 180, isClosed = true})` | centered on the origin |
| `capsule(r, length, {xFragments = 8, yFragments = 4, wTheta = 360, isClosed = true})` | along the y axis, from y = -`length` to 0, including the round ends |

- All methods are static, return `Sp3dObj`, and accept `Sp3dMaterial? material`.
- Split counts must be 1 or more. For `sphere` and `capsule`, use a `yFragments` of 2 or more.
- `sphere` and `capsule` have one fragment. `tile` and `cube` have one fragment for each split part. `circle`, `cone`, and `pillar` have one fragment for each face.

## UtilSp3dCommonParts

```dart
final List<Sp3dObj> background = [
  ...UtilSp3dCommonParts.coordinateArrows(255), // x: red, y: green, z: blue
  ...UtilSp3dCommonParts.worldMeshes(255),
];
```

- `static List<Sp3dObj> coordinateArrows(double h, {double r = 2, Sp3dMaterial? materialX, Sp3dMaterial? materialY, Sp3dMaterial? materialZ, bool isCube = false, bool useArrowHead = true, double arrowHeadR = 4, double arrowHeadH = 16, int layerNum = -1})`
- `static List<Sp3dObj> worldMeshes(double size, {Sp3dMaterial? material, int split = 5, bool isTwoSides = true, int layerNum = -2})`: grids on the xy, xz, and yz planes, from 0 to `size`.
- They cannot be touched. To always draw them behind other objects, use `Sp3dWorld(objs, useLayer: true)..initLayer()` of `simple_3d_renderer`.

## FSp3dMaterial

- Colors: `red`, `green`, `blue`, `orange`, `pink`, `purple`, `grey`, `white`, `black`.
- Each color has three types: `red` (filled, with a stroke of the same color), `redWire` (stroke only), `redNonWire` (filled, no stroke).
- These are shared static instances. Call `deepCopy()` before using or changing them.
- To make the edges visible, change the stroke color: `FSp3dMaterial.grey.deepCopy()..strokeColor = const Color.fromARGB(255, 0, 0, 255)`.

## Other Utilities

- `UtilBezier.bezierCurve(start, center, end, count)`: points of a curve that passes through `center`. `UtilBezier.bezierCurve2(start, ctrlPoint, end, count)` uses a control point. Both use only x and y, take z from `start`, and need a `count` of 2 or more.
- `VRange(min: 0.0, max: 1.0)` and `IntVRange(min: 0, max: 10)`: `getRandomInRange()`, `getCenterValue()`, `isInRange(v)`, `isOverlapping(other)`, `generateList(step)`.
- `UtilSearchValue.findClosestValue(list, v)` and `findClosestValueForDouble(list, v)`: these sort the given list in place.
- `UtilSp3dList.getIndexes(list, baseIndex)` and `serialize(lists)`: helpers for building vertex indexes.
