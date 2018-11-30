# Shape
- [point()]()
- [line()]()
- [rect()]()
- [ellipse()]()
- [arc()]()
- [triangle()]()
- [quad()]()
- [curve()]()
- [bezier()]()
- [radians()]()

---

### `point(_ x: CGFloat, _ y: CGFloat)`
### Available
iOS, OSX
### Examples
![](https://user-images.githubusercontent.com/8342213/49289623-ace34b80-f4e7-11e8-9c0d-78e9d2aaaf52.png)
```swift
point(30, 20)
point(85, 20)
point(85, 75)
point(30, 75)
```
### Description
Draws a point.

------

### `line(_ x1: CGFloat, _ y1: CGFloat, _ x2: CGFloat, _ y2: CGFloat)`
### Available
iOS, OSX
### Examples
![](https://user-images.githubusercontent.com/8342213/49289731-0cd9f200-f4e8-11e8-834a-e934e506abf0.png)
```swift
line(30, 20, 85, 75)
```
### Description
Draws a line.

------

### `rect(_ x: CGFloat, _ y: CGFloat, _ width: CGFloat, _ height: CGFloat)`
### Available
iOS, OSX
### Examples
![](https://user-images.githubusercontent.com/8342213/49289821-5a565f00-f4e8-11e8-8b25-55187cb9209f.png)
```swift
rect(30, 20, 55, 55)
```
### Description
Draws a rectangle.

------

### `ellipse(_ x: CGFloat, _ y: CGFloat, _ width: CGFloat, _ height: CGFloat)`
### Available
iOS, OSX
### Examples
![](https://user-images.githubusercontent.com/8342213/49289885-8d98ee00-f4e8-11e8-91c2-c4307b5669ff.png)
```swift
ellipse(56, 46, 55, 55)
```
### Description
Draws an ellipse.

------

### `arc(_ x: CGFloat, _ y: CGFloat, _ radius: CGFloat, _ start: CGFloat, _ stop: CGFloat)`
### Available
iOS, OSX
### Examples
![](https://user-images.githubusercontent.com/8342213/49290267-e9b04200-f4e9-11e8-8fd7-2391735fc18a.png)
```swift
arc(50, 50, 20, 0, PI+QUARTER_PI)
```
### Description
Draws an arc.

------

### `triangle(_ x1: CGFloat, _ y1: CGFloat, _ x2: CGFloat, _ y2: CGFloat, _ x3: CGFloat, _ y3: CGFloat)`
### Available
iOS, OSX
### Examples
![](https://user-images.githubusercontent.com/8342213/49290268-ea48d880-f4e9-11e8-9d6d-bcf062fef389.png)
```swift
triangle(30, 75, 58, 20, 86, 75)
```
### Description
Draws a triangle.

------

### `quad(_ x1: CGFloat, _ y1: CGFloat, _ x2: CGFloat, _ y2: CGFloat, _ x3: CGFloat, _ y3: CGFloat, _ x4: CGFloat, _ y4: CGFloat)`
### Available
iOS, OSX
### Examples
![](https://user-images.githubusercontent.com/8342213/49290270-eae16f00-f4e9-11e8-8f34-7dde523c64d2.png)
```swift
quad(38, 31, 86, 20, 69, 63, 30, 76)
```
### Description
Draws a triangle.

------

### `curve(_ cpx1: CGFloat, _ cpy1: CGFloat, _ x1: CGFloat, _ y1: CGFloat, _ x2: CGFloat, _ y2: CGFloat, _ cpx2: CGFloat, _ cpy2: CGFloat)`
### Available
iOS, OSX
### Examples
![](https://user-images.githubusercontent.com/8342213/49290271-eae16f00-f4e9-11e8-84a8-c8e05686a4e8.png)
```swift
curve(5, 26, 73, 24, 73, 61, 15, 65)
```
### Description
Draws a curved line.

------

### `bezier(_ x1: CGFloat, _ y1: CGFloat, _ cpx1: CGFloat, _ cpy1: CGFloat, _ cpx2: CGFloat, _ cpy2: CGFloat, _ x2: CGFloat, _ y2: CGFloat)`
### Available
iOS, OSX
### Examples
![](https://user-images.githubusercontent.com/8342213/49290263-e917ab80-f4e9-11e8-8112-8d01b98c1bf7.png)
```swift
bezier(85, 20, 10, 10, 90, 90, 15, 80)
```
### Description
Draws a Bezier curve.

------

### `radians(_ degrees: CGFloat) -> CGFloat`
### Available
iOS, OSX
### Examples
```swift
let deg = 45
let rad = radians(deg)
```
### Description
Converts a degree measurement to its corresponding value in radians.

------
