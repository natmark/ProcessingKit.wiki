# Text
- [text()](https://github.com/natmark/ProcessingKit/wiki/Text#text_-str-string-_-x-cgfloat-_-y-cgfloat)
- [textWidth()](https://github.com/natmark/ProcessingKit/wiki/Text#textwidth_-str-string---cgfloat)
- [textSize()](https://github.com/natmark/ProcessingKit/wiki/Text#textsize_-size-cgfloat)
- [textFont()](https://github.com/natmark/ProcessingKit/wiki/Text#textfont_-font-uifont)
- [textAlign()](https://github.com/natmark/ProcessingKit/wiki/Text#textalign_-allignx-nstextalignment)

---

### `text(_ str: String, _ x: CGFloat, _ y: CGFloat)`
### `text(_ str: String, _ x: CGFloat, _ y: CGFloat, _ width: CGFloat, _ height: CGFloat)`
### Available
iOS, OSX
### Examples
![](https://user-images.githubusercontent.com/8342213/49291012-0c435a80-f4ec-11e8-8981-dbae8d5d7660.png)
```swift
textSize(32)
fill(0, 102, 153)
text("word", 10, 60)
```
### Description
Draws a text.

------

### `textWidth(_ str: String) -> CGFloat`
### Available
iOS, OSX
### Examples
```swift
print(textWidth("Hello"))
```
### Description
returns the width of text string.

------

### `textSize(_ size: CGFloat)`
### Available
iOS, OSX
### Examples
```swift
textSize(32)
```
### Description
Sets the current font size.

------

### `textFont(_ font: UIFont)`
### Available
iOS, OSX
### Examples
```swift
textFont(UIFont(name: "ArialMT", size: 32))
```
### Description
Sets the current font style.

------

### `textAlign(_ allignX: NSTextAlignment)`
### Available
iOS, OSX
### Examples
![](https://user-images.githubusercontent.com/8342213/49291380-727cad00-f4ed-11e8-99b2-2ab7571840c7.png)
```swift
textAlign(.center)
text("EFGH", 50, 50)
textAlign(.left)
text("IJKL", 50, 70)
```
### Description
Sets the current alignment for drawing text. 

※ Currently not supported align right. [issue #108](https://github.com/natmark/ProcessingKit/issues/108)

------
