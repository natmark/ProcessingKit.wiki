# Structure

## `setup()`
### Examples
```
func setup() {
  // setup() runs once
}
```
### Description
The setup() function is run once, when the program starts. It's used to define initial enviroment properties such as screen size and to load media such as images and fonts as the program starts. There can only be one setup() function for each program and it shouldn't be called again after its initial execution.

------

## `draw()`
### Examples
```
func draw() {
  // Loops forever, until stopped 
}
```
### Description
Called directly after setup(), the draw() function continuously executes the lines of code contained inside its block until the program is stopped or noLoop() is called. draw() is called automatically and should never be called explicitly. All Processing programs update the screen at the end of draw(), never earlier.

------

## `loop()`
### Example
```
func setup() {
    noLoop()
}

func draw() {
}

func fingerTapped() {
    loop()
}
```
### Description
By default, Processing loops through draw() continuously, executing the code within it. However, the draw() loop may be stopped by calling noLoop(). In that case, the draw() loop can be resumed with loop().

------

## `noLoop()`
### Example
```
func draw() {
}

func fingerTapped() {
    noLoop()
}
```
### Description
Stops Processing from continuously executing the code within draw(). If loop() is called, the code in draw() begins to run continuously again. If using noLoop() in setup(), it should be the last line inside the block.
