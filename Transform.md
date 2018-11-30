# Transform
- [pushMatrix()](https://github.com/natmark/ProcessingKit/wiki/Transform#pushmatrix)
- [popMatrix()](https://github.com/natmark/ProcessingKit/wiki/Transform#popmatrix)
- [scale()](https://github.com/natmark/ProcessingKit/wiki/Transform#scale_-s-cgfloat)
- [shear()](https://github.com/natmark/ProcessingKit/wiki/Transform#shear_-anglex-cgfloat-_-angley-cgfloat)
- [rotate()](https://github.com/natmark/ProcessingKit/wiki/Transform#rotate_-angle-cgfloat)
- [translate()](https://github.com/natmark/ProcessingKit/wiki/Transform#translate_-x-cgfloat-_-y-cgfloat)

---

### `pushMatrix()`
### Available
iOS, OSX
### Examples
![](https://user-images.githubusercontent.com/8342213/49291748-b02e0580-f4ee-11e8-8d62-dfa5391edada.png)
```swift
fill(255, 255, 255)
rect(0, 0, 50, 50)  // White rectangle

pushMatrix()
translate(30, 20)
fill(0, 0, 0)
rect(0, 0, 50, 50)  // Black rectangle
popMatrix()

fill(100, 100, 100)
rect(15, 10, 50, 50)  // Gray rectangle
```
### Description
Pushes the current transformation matrix onto the matrix stack

---

### `popMatrix()`
### Available
iOS, OSX
### Examples
![](https://user-images.githubusercontent.com/8342213/49291748-b02e0580-f4ee-11e8-8d62-dfa5391edada.png)

```swift
fill(255, 255, 255)
rect(0, 0, 50, 50)  // White rectangle

pushMatrix()
translate(30, 20)
fill(0, 0, 0)
rect(0, 0, 50, 50)  // Black rectangle
popMatrix()

fill(100, 100, 100)
rect(15, 10, 50, 50)  // Gray rectangle
```
### Description
Pops the current transformation matrix off the matrix stack

---

### `scale(_ s: CGFloat)`
### `scale(_ x: CGFloat, _ y: CGFloat)`
### Available
iOS, OSX
### Examples
![](https://user-images.githubusercontent.com/8342213/49291937-26cb0300-f4ef-11e8-8897-50a00eceb12a.png)

```swift
rect(30, 20, 50, 50)
scale(0.5)
rect(30, 20, 50, 50)
```
### Description
Increases or decreases the size of a shape by expanding and contracting vertices

---

### `shear(_ angleX: CGFloat, _ angleY: CGFloat)`
### Available
iOS, OSX
### Examples
![](https://user-images.githubusercontent.com/8342213/49292205-f9cb2000-f4ef-11e8-84da-8b4f6381c35c.png)

```swift
shear(QUARTER_PI, 0)
rect(10, 10, 30, 30)
```
### Description
Shears a shape.

---

### `rotate(_ angle: CGFloat)`
### Available
iOS, OSX
### Examples
![](https://user-images.githubusercontent.com/8342213/49292404-7f4ed000-f4f0-11e8-8222-c8314541a12a.png)

```swift
translate(width/2, height/2)
rotate(PI/3.0)
rect(-26, -26, 52, 52)
```
### Description
Rotates the amount specified by the angle parameter.

---

### `translate(_ x: CGFloat, _ y: CGFloat)`
### Available
iOS, OSX
### Examples
![](https://user-images.githubusercontent.com/8342213/49292406-7f4ed000-f4f0-11e8-9f5b-f72f6a207f3a.png)

```swift
translate(30, 20)
rect(0, 0, 55, 55)
```
### Description
Specifies an amount to displace objects within the display window.
