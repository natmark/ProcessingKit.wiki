# Date
- [millis()](https://github.com/natmark/ProcessingKit/wiki/Date#millis---int-)
- [second()](https://github.com/natmark/ProcessingKit/wiki/Date#second---int-)
- [minute()](https://github.com/natmark/ProcessingKit/wiki/Date#minute---int-)
- [hour()](https://github.com/natmark/ProcessingKit/wiki/Date#hour---int-)
- [day()](https://github.com/natmark/ProcessingKit/wiki/Date#day---int-)
- [month()](https://github.com/natmark/ProcessingKit/wiki/Date#month---int-)
- [year()](https://github.com/natmark/ProcessingKit/wiki/Date#year---int-)

---

### `millis() -> Int `
### Available
iOS, OSX
### Examples
```swift
let m = millis()
```
### Description
The millis() function returns the current millisecond as a value from 0 - 999.

※ [Bug] millis() behavior is different in Processing and ProcessingKit [issue #107](https://github.com/natmark/ProcessingKit/issues/107)

------

### `second() -> Int `
### Available
iOS, OSX
### Examples
```swift
let s = second()
```
### Description
The second() function returns the current second as a value from 0 - 59.

------

### `minute() -> Int `
### Available
iOS, OSX
### Examples
```swift
let m = minute()
```
### Description
The minute() function returns the current minute as a value from 0 - 59.

------

### `hour() -> Int `
### Available
iOS, OSX
### Examples
```swift
let h = hour()
```
### Description
The hour() function returns the current hour as a value from 0 - 23.

------

### `day() -> Int `
### Available
iOS, OSX
### Examples
```swift
let d = day()
```
### Description
The day() function returns the current day as a value from 1 - 31

------

### `month() -> Int `
### Available
iOS, OSX
### Examples
```swift
let m = month()
```
### Description
The month() function returns the current month as a value from 1 - 12.

------

### `year() -> Int `
### Available
iOS, OSX
### Examples
```swift
let y = year()
```
### Description
The year() function returns the current year as an integer (2003, 2004, 2005, etc).


