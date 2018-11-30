# Gesture
- [fingerPressed](https://github.com/natmark/ProcessingKit/wiki/Gesture#fingerpressed-bool)
- [touchX](https://github.com/natmark/ProcessingKit/wiki/Gesture#touchx-cgfloat)
- [touchY](https://github.com/natmark/ProcessingKit/wiki/Gesture#touchy-cgfloat)
- [touches](https://github.com/natmark/ProcessingKit/wiki/Gesture#touches-setcgpoint-)
- [mousePressed](https://github.com/natmark/ProcessingKit/wiki/Gesture#mousepressed-bool)
- [mouseX](https://github.com/natmark/ProcessingKit/wiki/Gesture#mousex-cgfloat)
- [mouseY](https://github.com/natmark/ProcessingKit/wiki/Gesture#mousey-cgfloat)
- [func didTap()]()
- [func didRelease()]()
- [func didDrag()]()
- [func didSwipe()]()
- [func didPinch()]()
- [func didRotate()]()
- [func didLongPress()]()
- [func didClick()]()
- [func didRelease()]()
- [func didDrag()]()
- [func didMove()]()
- [func didMagnify()]()
- [func didRotate()]()
- [func didPress()]()
- [func didScroll()]()

---

### `fingerPressed: Bool`
### Available
iOS
### Examples
```swift
func draw() {
    if fingerPressed {
        ellipse(touchX, touchY, 10, 10)
    }
}
```
### Description

------

### `touchX: CGFloat`
### Available
iOS
### Examples
```swift
func draw() {
    if fingerPressed {
        ellipse(touchX, touchY, 10, 10)
    }
}
```
### Description

------

### `touchY: CGFloat`
### Available
iOS
### Examples
```swift
func draw() {
    if fingerPressed {
        ellipse(touchX, touchY, 10, 10)
    }
}
```
### Description

------

### `touches: Set<CGPoint> `
### Available
iOS
### Examples
```swift
func draw() {
    if fingerPressed {
        for touch in touches {
            ellipse(touch.x, touch.y, 10, 10)
        }
    }
}
```
### Description

------

### `mousePressed: Bool`
### Available
OSX
### Examples
```swift
func draw() {
    if mousePressed {
        ellipse(mouseX, mouseY, 10, 10)
    }
}
```
### Description

------

### `mouseX: CGFloat`
### Available
OSX
### Examples
```swift
func draw() {
    if mousePressed {
        ellipse(mouseX, mouseY, 10, 10)
    }
}
```
### Description

------

### `mouseY: CGFloat`
### Available
OSX
### Examples
```swift
func draw() {
    if mousePressed {
        ellipse(mouseX, mouseY, 10, 10)
    }
}
```
### Description

------

### `func didTap()`
### Available
iOS
### Examples
```swift
func didTap() {
    // Called when tapped
}
```
### Description

------

### `func didRelease()`
### Available
iOS
### Examples
```swift
func didTap() {
    // Called when release
}
```
### Description

------

### `func didDrag()`
### Available
iOS
### Examples
```swift
func didDrag() {
    // Called when dragged
}
```
### Description

------

### `func didSwipe(direction: UISwipeGestureRecognizer.Direction)`
### Available
iOS
### Examples
```swift
func didSwipe(direction: UISwipeGestureRecognizer.Direction) {
    // Called when swiped
}
```
### Description

------

### `func didPinch(scale: CGFloat, velocity: CGFloat)`
### Available
iOS
### Examples
```swift
func didPinch(scale: CGFloat, velocity: CGFloat) {
    // Called when pinched
}
```
### Description

------

### `func didRotate(rotation: CGFloat, velocity: CGFloat)`
### Available
iOS
### Examples
```swift
func didRotate(rotation: CGFloat, velocity: CGFloat) {
    // Called when pinched
}
```
### Description

------

### `func didLongPress()`
### Available
iOS
### Examples
```swift
func didLongPress() {
    // Called when long pressed
}
```
### Description

------

### `func didClick()`
### Available
OSX
### Examples
```swift
func didClick() {
    // Called when clicked
}
```
### Description

------

### `func didRelease()`
### Available
OSX
### Examples
```swift
func didRelease() {
    // Called when released
}
```
### Description

------

### `func didDrag()`
### Available
OSX
### Examples
```swift
func didDrag() {
    // Called when dragged
}
```
### Description

------

### `func didMove()`
### Available
OSX
### Examples
```swift
func didMove() {
    // Called when moved
}
```
### Description

------

### `func didMagnify(magnification: CGFloat)`
### Available
OSX
### Examples
```swift
func didMagnify(magnification: CGFloat) {
    // Called when magnified
}
```
### Description

------

### `func didRotate(rotation: CGFloat, inDegrees: CGFloat)`
### Available
OSX
### Examples
```swift
func didRotate(rotation: CGFloat, inDegrees: CGFloat) {
    // Called when rotated
}
```
### Description

------

### `func didPress()`
### Available
OSX
### Examples
```swift
func didPress() {
    // Called when pressed
}
```
### Description

------

### `func didScroll(x: CGFloat, y: CGFloat)`
### Available
OSX
### Examples
```swift
func didScroll(x: CGFloat, y: CGFloat) {
    // Called when scrolled
}
```
### Description

------
