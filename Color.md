# Color
- [background()](https://github.com/natmark/ProcessingKit/wiki/Color#background_-color-uicolor)
- [clear()](https://github.com/natmark/ProcessingKit/wiki/Color#clear)
- [fill()](https://github.com/natmark/ProcessingKit/wiki/Color#fill_-color-uicolor)
- [stroke()](https://github.com/natmark/ProcessingKit/wiki/Color#stroke_-color-uicolor)
- [strokeWeight()](https://github.com/natmark/ProcessingKit/wiki/Color#strokeweight_-weight-cgfloat)
- [noFill()](https://github.com/natmark/ProcessingKit/wiki/Color#nofill)
- [noStroke()](https://github.com/natmark/ProcessingKit/wiki/Color#nostroke)

---

### `background(_ color: UIColor)`
### `background(_ r: CGFloat, _ g: CGFloat, _ b: CGFloat, _ a: CGFloat = 255)`
### Available
iOS, OSX
### Examples
![](https://user-images.githubusercontent.com/8342213/49279694-81eafe80-f4cb-11e8-94cf-f554135bb795.png)
```swift
background(255, 204, 0)
```
### Description

------

### `clear()`
### Available
iOS, OSX
### Examples
```swift
clear()
```

### Description
This function clears everything in a ProcessingView object.

------

### `fill(_ color: UIColor)`
### `fill(_ r: CGFloat, _ g: CGFloat, _ b: CGFloat, _ a: CGFloat = 255)`
### Available
iOS, OSX
### Examples
![](https://user-images.githubusercontent.com/8342213/49281631-62a2a000-f4d0-11e8-8a1b-d59c735d4493.png)
```swift
fill(204, 102, 0)
rect(30, 20, 55, 55)
```

### Description

------

### `stroke(_ color: UIColor)`
### `stroke(_ r: CGFloat, _ g: CGFloat, _ b: CGFloat, _ a: CGFloat = 255)`
### Available
iOS, OSX
### Examples
![](https://user-images.githubusercontent.com/8342213/49281778-c5943700-f4d0-11e8-93a1-0c477910ac85.png)
```swift
stroke(204, 102, 0)
rect(30, 20, 55, 55)
```

### Description

------

### `strokeWeight(_ weight: CGFloat)`
### Available
iOS, OSX
### Examples
![](https://user-images.githubusercontent.com/8342213/49281931-30de0900-f4d1-11e8-94ad-e7701682a392.png)
```swift
strokeWeight(1)
line(20, 20, 80, 20)
strokeWeight(4)
line(20, 40, 80, 40)
strokeWeight(10)
line(20, 70, 80, 70)
```

### Description

---

### `noFill()`
### Available
iOS, OSX
### Examples
```swift
noFill()
```

### Description
Disables filling geometry

---

### `noStroke()`
### Available
iOS, OSX
### Examples
```swift
noStroke()
```

### Description
Disables drawing the stroke (outline)