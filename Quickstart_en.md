# ProcessingKit Quickstart
This guide is a Quickstart tutorial for getting up to use ProcessingKit.

## Create iOS Project
1. Open Xcode
2. Click `Create a New Xcode project`
3. Click `Single View App`
<img src="https://user-images.githubusercontent.com/8342213/49272277-54df2180-f4b4-11e8-95cb-cba15d04ad4d.png" width="50%">

## Install ProcessingKit via CocoaPods
ProcessingKit is compatible with [Carthage](https://github.com/Carthage/Carthage) and[CocoaPods](https://github.com/CocoaPods/CocoaPods). You can install ProcessingKit using these package manager.
This tutorial will use CocoaPods.

### Install CocoaPods
Using `RubyGems` to install CocoaPods.

```zsh
$ sudo gem install cocoapods
```

### Generate `Podfile`
Run `pod init` command in project root directory.
```zsh
$ ls
ProcessingKitWiki         ProcessingKitWiki.xcodeproj

$ pod init # Generate Podfile automatically
$ ls
Podfile                    ProcessingKitWiki
ProcessingKitWiki.xcodeproj
```

Add `pod "ProcessingKit"` into your `Podfile`

``` ruby
# Uncomment the next line to define a global platform for your project
# platform :ios, '9.0'

target 'ProcessingKitWiki' do
  # Comment the next line if you're not using Swift and don't want to use dynamic frameworks
  use_frameworks!

  # Pods for ProcessingKitWiki
  pod "ProcessingKit"  # Add this line
end
```

### Install ProcessingKit using CocoaPods
Run `pod install` to install ProcessingKit.
```zsh
$ pod install
Analyzing dependencies
Downloading dependencies
Installing ProcessingKit (1.2.0)
Generating Pods project
Integrating client project

[!] Please close any current Xcode sessions and use `ProcessingKitWiki.xcworkspace` for this project from now on.
Sending stats
Pod installation complete! There is 1 dependency from the Podfile and 1 total pod installed.
```

After running `pod install`. `Podfile.lock`, `Pods` and `ProcessingKitWiki.xcworkspace` are generated.
```zsh
$ ls
Podfile                       ProcessingKitWiki
Podfile.lock                  ProcessingKitWiki.xcodeproj
Pods                          ProcessingKitWiki.xcworkspace
```

Open `.xcworkspace` file then lunch Xcode. 

<img src="https://user-images.githubusercontent.com/8342213/49273536-a1c4f700-f4b8-11e8-8316-4741cb7a2198.png" width="50%">

## Draw shape using ProcessingKit
Create New Swift file from Xcode->File->New->File.

<img src="https://user-images.githubusercontent.com/8342213/49273812-84dcf380-f4b9-11e8-9a16-90413e4becc8.png" width="50%">

import `ProcessingKit` and create custom class inherits from ProcessingView.

```Swift
import ProcessingKit

class SampleView: ProcessingView {
}
```

Implement `setup()` and `draw()` methods.

```Swift
import ProcessingKit

class SampleView: ProcessingView {
  func setup() {
    // The setup() function is run once, when the view instantiated.
  }
  
  func draw() {
    // Called directly after setup(), the draw() function continuously executes the lines of code contained inside its block until the program is stopped or noLoop() is called.
  }
}
```

Draw a red circle with redius 50 on (x: 100, y: 100).
```Swift
import ProcessingKit

class SampleView: ProcessingView {
    func setup() {
        fill(255, 0, 0)
        ellipse(100, 100, 50, 50)
    }
    func draw() {

    }
}
```

Open `ViewController.swift`.

```Swift
import UIKit

class ViewController: UIViewController {

    override func viewDidLoad() {
        super.viewDidLoad()
        // Do any additional setup after loading the view, typically from a nib.

        let sampleView = SampleView(frame: self.view.frame) // Add this line
        self.view.addSubview(sampleView) // Add this line
    }


}
```
Instantiate `sampleView` and `addSubView`.

## Run iOS Project
Run iOS Project from Xcode->Product->Run.

<img src="https://user-images.githubusercontent.com/8342213/49275329-57467900-f4be-11e8-9fc1-c6103e5175bc.png" width="30%">


A red circle with a radius of 50 is drew at the point of (x: 100, y: 100).