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

- [didTap()]()
- [didRelease()]()
- [didDrag()]()
- [didSwipe()]()
- [didPinch()]()
- [didRotate()]()
- [didLongPress()]()
- [didClick()]()
- [didRelease()]()
- [didDrag()]()
- [didMove()]()
- [didMagnify()]()
- [didRotate()]()
- [didPress()]()
- [didScroll()]()