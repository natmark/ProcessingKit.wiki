# Gesture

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
