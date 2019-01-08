## Dynamic Type

Content extracted from [Building Apps with Dynamic Type - WWDC 2017](https://developer.apple.com/videos/play/wwdc2017/245/)  

### What is
Allows users to define larger/smaller text sizes so iOS can adapt content to a better visual experience. Really good Accessibility feature.
Improved on iOS 11. All text styles adapt for all twelve text sizes.

### API
#### Storyboard
1. To set a dynamic type font, change view's `font` property to one of the text styles. [Body, Callout, ...]
2. Can check  `Dynamic Type - Automatically Adjusts Font` to allow the view to auto update itself when user update text size with the app running.

#### Programmatically
##### Set font for text style + updates
```Swift
label.font = UIFont.preferredFont(forTextStyle: .body)
label. adjustsFontForContentSizeCategory = true
```

##### Custom fonts
```Swift
// custom font is scaled accordingly to text size
label.font = UIFontMetrics.default.scaledFont(for: customFont)

// custom font is scaled following a text style pattern
label.font = UIFontMetrics(forTextStyle: .title1).scaledFont(for: customFont)
```

##### Web Views
```css
body {
   font: -apple-system-body // available on apple devices only
}
h1 {
   font-size: 1.3rem;
}
```

### Accommodating Large Text
#### Avoid Constant Values Based on Default Text Size
With fixed distance from two labels, as an example, will have texts overlapping each other once the constraints are not dynamic as the text.

With Auto Layout System Spacing Constraints, in iOS 11 we can use baselines anchors to improve how view adapts to different sizes:
```Swift
secondLabel.firstBaselineAnchor.constraintEqualToSystemSpacingBelow(firstLabel.lastBaselineAnchor, multiplier: 1.0)
```
For better results we can adjust the multiplier value.

#### Techniques
- Change layout to use vertical stacks for larger font sizes, so elements can take the full width of the screen.
- To do alternate layout based on user text size, we can access `traitCollection.preferredContentSizeCategory` or `UIApplication.shared.preferredContentSizeCategory` that can return from .extraSmall to .extraExtraExtraLarge.
```Swift
if traitCollection.preferredContentSizeCategory > .extraExtraLarge {
    // vertically stack
} else {
    // default layout
}
```

#### Table Views
Standard table view cells adapt layout for Dynamic Type
Cell heights are based on their content

#### iOS versions
* iOS 9 and earlier - Listen UIContentSizeCategoryDidChange notification and manually update the font.
* iOS 10 - When adjustsFontForContentSizeCategory property of UILabel, UITextField and UITextView is set to true, the font is automatically updated when the user changes their preferred font size.

From iOS 10 you can also get a font compatible with traits (like the size class) using preferredFont(forTextStyle:compatibileWith:).

There were six UIFontTextStyle values when introduced with iOS 7 (.headline, .subheadline, .body, .footnote, .caption1, caption2). iOS 9 added four more styles (.title1, .title2, .title3 and .callout). iOS 11 adds the large title style (.largeTitle).
