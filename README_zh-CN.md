# Parma

使用纯 SwiftUI 组件显示 Markdown。利用 `ViewBuilder` 的优势，为 `Text` 和 `View` 实现自定义外观。

## 示例

```swift
import Parma

struct ContentView: View {
    var markdown = "I'm **Strong**."
    
    var body: some View {
        Parma(markdown)
    }
}
```

更多示例请参考 [Demo 应用][1]。

## Markdown 支持

### 已支持
* 1-6 级标题
* 段落
* 多级无序列表
* 多级有序列表
    * 句点分隔符
    * 括号分隔符
* 图片（需要额外配置）
* 行内文本
    * 加粗
    * 斜体
    * 代码

### 未来版本可能支持
* 分割线
* 引用块
* 代码块

### 不支持
* 行内超链接

## 安装

### 环境要求
* Xcode 11.0 或更高版本
* Swift 5 或更高版本
* iOS 13.0 / macOS 10.15 或更高部署目标

### Swift Package Manager

[Swift Package Manager][2] 是一个用于管理 Swift 代码分发的工具。它集成了 Swift 构建系统，可自动下载、编译和链接各平台的依赖项。

通过 [Xcode 的图形界面][3] 将 `Parma` 添加为依赖项，包地址为 `https://github.com/dasautoooo/Parma`。

### CocoaPods

[CocoaPods](https://cocoapods.org) 是一个 Cocoa 项目的依赖管理器。使用和安装说明请访问其网站。要在 Xcode 项目中使用 CocoaPods 集成 `Parma`，请在 `Podfile` 中指定：

```ruby
pod 'Parma'
```

## 外观自定义

要自定义 `Text` 样式和 `View`，请创建一个遵循 `ParmaRenderable` 协议的新渲染器，仅重新实现符合您需求的方法。最后，在创建 `Parma` 视图时将自定义渲染器指定为新渲染器。

```swift
import Parma

struct ContentView: View {
    var markdown = "I'm **Strong**."
    
    var body: some View {
        Parma(markdown, render: MyRender())
    }
}

struct MyRender: ParmaRenderable {
    ...
}
```

这里有一个 [Demo 应用][4]，修改了以下一些委托方法，供大家参考。

```swift
/// 定义标题文本样式。
/// - Parameters:
///   - level: 标题级别。
///   - textView: 从捕获的标题字符串生成的 textView。
func heading(level: HeadingLevel?, textView: Text) -> Text

/// 定义段落文本样式。
/// - Parameter text: 从段落中捕获的文本字符串。
func paragraph(text: String) -> Text

/// 定义纯文本样式。如无特殊用途，不建议修改此项。
/// - Parameter text: 从 markdown 中捕获的文本字符串。
func plainText(_ text: String) -> Text

/// 定义加粗文本样式。
/// - Parameter textView: 从捕获的加粗字符串生成的 textView。
func strong(textView: Text) -> Text

/// 定义斜体文本样式。
/// - Parameter textView: 从捕获的斜体字符串生成的 textView。
func emphasis(textView: Text) -> Text

/// 定义链接文本样式。
/// - Parameters:
///   - textView: 从捕获的链接字符串生成的 textView。
///   - destination: 链接的目标地址。
func link(textView: Text, destination: String?) -> Text

/// 定义代码文本样式。
/// - Parameter text: 从代码中捕获的文本字符串。
func code(_ text: String) -> Text

/// 定义标题视图的样式。
/// - Parameters:
///   - level: 标题级别。
///   - view: 包含标题文本的视图。
func headingBlock(level: HeadingLevel?, view: AnyView) -> AnyView

/// 定义段落视图的样式。
/// - Parameter view: 包含属于该段落的视图的视图。
func paragraphBlock(view: AnyView) -> AnyView

/// 定义列表项的样式。
/// - Parameter attributes: 包含该项的列表的属性。必须考虑这些属性以正确渲染列表项。
/// - Parameter index: 列表项的规范化索引。例如，一级列表中第三项的索引为 `[2]`，其父列表第四项下的子列表中第二项的索引为 `[3, 1]`。
/// - Parameter view: 包含属于该项的视图的视图。
func listItem(attributes: ListAttributes, index: [Int], view: AnyView) -> AnyView

/// 定义图片视图的样式。
/// - Parameter urlString: 该图片视图的 URL 字符串。
/// - Parameter altTextView: 包含替代文本的视图。
func imageView(with urlString: String, altTextView: AnyView?) -> AnyView
```

## 名称由来

[帕尔马][5] 是意大利北部的一座城市，以其建筑、音乐和艺术闻名。选择这个城市名作为项目名的原因是 [詹巴蒂斯塔·博多尼][6]，一位著名的排版师，他大半生都在这座城市生活和工作。

博多尼是帕尔马的意大利排版师和字体设计师。在他的一生中，他设计了许多如今被称为 [Bodoni][7] 的字体。每台 Mac 都内置了 Bodoni 字体，可免费使用。

## 致谢

本包基于 [Down][8] 构建，这是一个 Swift 的 Markdown 解析器。

[1]:	https://github.com/dasautoooo/ParmaDemo
[2]:	https://swift.org/package-manager/
[3]:	https://developer.apple.com/documentation/xcode/adding_package_dependencies_to_your_app
[4]:	https://github.com/dasautoooo/ParmaDemo
[5]:	https://en.wikipedia.org/wiki/Parma
[6]:	https://en.wikipedia.org/wiki/Giambattista_Bodoni
[7]:	https://en.wikipedia.org/wiki/Bodoni
[8]:	https://github.com/iwasrobbed/Down