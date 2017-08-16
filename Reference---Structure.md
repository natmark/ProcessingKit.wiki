# `draw()`
## Examples
```
func draw() {
  // Loops forever, until stopped 
}
```
## Description
Called directly after setup(), the draw() function continuously executes the lines of code contained inside its block until the program is stopped or noLoop() is called. draw() is called automatically and should never be called explicitly. All Processing programs update the screen at the end of draw(), never earlier.

# `noLoop()`
## Example
```
func draw() {
}

func fingerTapped() {
    noLoop()
}
```
## Description
Stops Processing from continuously executing the code within draw(). If loop() is called, the code in draw() begins to run continuously again. If using noLoop() in setup(), it should be the last line inside the block.
