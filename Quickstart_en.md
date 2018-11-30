# ProcessingKit Quickstart
This guide is a Quickstart tutorial for getting up to use ProcessingKit.

## Create iOS Project
1. Open Xcode
2. Click `Create a New Xcode project`
3. Click `Single View App`
<img src="https://user-images.githubusercontent.com/8342213/49272277-54df2180-f4b4-11e8-95cb-cba15d04ad4d.png" width="50%">

## Install ProcessingKit via CocoaPods
ProcessingKitは、[Carthage](https://github.com/Carthage/Carthage)もしくは[CocoaPods](https://github.com/CocoaPods/CocoaPods)を利用してダウンロード可能です。
このチュートリアルではCocoaPodsを利用します。

### CocoaPodsをインストールする
`RubyGems` を用いてインストールすることが可能です

```zsh
$ sudo gem install cocoapods
```

### Podfileを生成する
プロジェクトファイル(例では `ProcessingKitWiki` というプロジェクト名)と同じ階層に`Podfile` というファイルを生成します。
```zsh
$ ls
ProcessingKitWiki         ProcessingKitWiki.xcodeproj

$ pod init # Podfileを生成する
$ ls
Podfile                    ProcessingKitWiki
ProcessingKitWiki.xcodeproj
```

Podfileの中身は以下のようにします

``` ruby
# Uncomment the next line to define a global platform for your project
# platform :ios, '9.0'

target 'ProcessingKitWiki' do
  # Comment the next line if you're not using Swift and don't want to use dynamic frameworks
  use_frameworks!

  # Pods for ProcessingKitWiki
  pod "ProcessingKit"  # この行を追加
end
```

### CocoaPods経由でProcessingKitをインストールする
`pod install` コマンドを用いて、ProcessingKitをインストールします。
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

`pod install` の後にディレクトリを確認すると
```zsh
$ ls
Podfile                       ProcessingKitWiki
Podfile.lock                  ProcessingKitWiki.xcodeproj
Pods                          ProcessingKitWiki.xcworkspace
```

`.xcworkspace` というファイルができているので、このファイルを開いてXcodeを立ち上げます。
<img src="https://user-images.githubusercontent.com/8342213/49273536-a1c4f700-f4b8-11e8-8316-4741cb7a2198.png" width="50%">

## ProcessingKitを使って、図形を描画する
Xcodeの File->New->File から新規のSwiftファイルを生成します。

<img src="https://user-images.githubusercontent.com/8342213/49273812-84dcf380-f4b9-11e8-9a16-90413e4becc8.png" width="50%">

`ProcessingKit` をimportして、`ProcessingView` を継承したクラスを作成します。

```Swift
import ProcessingKit

class SampleView: ProcessingView {
}
```

作成したクラスに `setup()` メソッド と `draw()` メソッドを実装します

```Swift
import ProcessingKit

class SampleView: ProcessingView {
  func setup() {
    // setupにはViewの生成時に1度だけ実行させる処理を書きます
  }
  
  func draw() {
    // drawには毎フレーム実行させる処理を書きます
  }
}
```

半径50の赤色の円を(x: 100, y: 100)に描画します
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

作成した`SampleView`を画面に表示します。`ViewController.swift`を開いて

```Swift
import UIKit

class ViewController: UIViewController {

    override func viewDidLoad() {
        super.viewDidLoad()
        // Do any additional setup after loading the view, typically from a nib.

        let sampleView = SampleView(frame: self.view.frame) //この行を追加
        self.view.addSubview(sampleView) //この行を追加
    }


}
```
上記のように、`sampleView` のインスタンスを生成して`addSubView`します。

## iOSプロジェクトを実行する
XcodeからProduct->Runすると、アプリを実行できます。

<img src="https://user-images.githubusercontent.com/8342213/49275329-57467900-f4be-11e8-9fc1-c6103e5175bc.png" width="30%">

(x:100, y:100) の地点に半径50の赤い円が表示できました。