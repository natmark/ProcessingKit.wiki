# Vertex
- [beginShape()](https://github.com/natmark/ProcessingKit/wiki/Vertex#beginshape_-kind-beginshapekind--none)
- [endShape()](https://github.com/natmark/ProcessingKit/wiki/Vertex#endshape_-mode-endshapemode--none)
- [vertex()](https://github.com/natmark/ProcessingKit/wiki/Vertex#vertex_-x-cgfloat-_-y-cgfloat)

---

### `beginShape(_ kind: BeginShapeKind = .none)`
### Available
iOS, OSX
### Examples
![](https://user-images.githubusercontent.com/8342213/49292904-e325c880-f4f1-11e8-8b89-2d453fbe2646.png)
```swift
beginShape(.triangles)
vertex(30, 75)
vertex(40, 20)
vertex(50, 75)
vertex(60, 20)
vertex(70, 75)
vertex(80, 20)
endShape()
```
### Description
Using the beginShape() and endShape() functions allow creating more complex forms.

---

### `endShape(_ mode: EndShapeMode = .none)`
### Available
iOS, OSX
### Examples
![](https://user-images.githubusercontent.com/8342213/49292905-e325c880-f4f1-11e8-85f8-b51c0939fae9.png)

```swift
beginShape()
vertex(20, 20)
vertex(45, 20)
vertex(45, 80)
endShape(.close)

beginShape()
vertex(50, 20)
vertex(75, 20)
vertex(75, 80)
endShape()
```
### Description
Using the beginShape() and endShape() functions allow creating more complex forms.

---

### `vertex(_ x: CGFloat, _ y: CGFloat)`
### Available
iOS, OSX
### Examples

```swift
vertex(30, 20)
```
### Description
vertex() is used to specify the vertex coordinates for points, lines, triangles, quads, and polygons.

---
