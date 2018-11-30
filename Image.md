# Image
- [image()](https://github.com/natmark/ProcessingKit/wiki/Color#background_-color-uicolor)
- [drawImage()](https://github.com/natmark/ProcessingKit/wiki/Color#clear)

---

### `image(_ img: UIImage, _ x: CGFloat, _ y: CGFloat)`
### `image(_ img: UIImage, _ x: CGFloat, _ y: CGFloat, _ width: CGFloat, _ height: CGFloat)`
### Available
iOS
### Examples
![](https://user-images.githubusercontent.com/8342213/49288958-95a35e80-f4e5-11e8-8d0d-30344bac3b48.png)
```swift
image(UIImage(named: "logo"), 0, 0, 100, 100)
```
### Description
The image() function draws an image to the display window.

------

### `drawImage(_ img: NSImage, _ x: CGFloat, _ y: CGFloat)`
### `drawImage(_ img: NSImage, _ x: CGFloat, _ y: CGFloat, _ width: CGFloat, _ height: CGFloat)`
### Available
OSX
### Examples
![](https://user-images.githubusercontent.com/8342213/49288958-95a35e80-f4e5-11e8-8d0d-30344bac3b48.png)

```swift
drawImage(NSImage(named: "logo"), 0, 0, 100, 100)

```

### Description
The drawImage() function draws an image to the display window.

------
