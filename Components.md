### TUIAppTopBar
`TUIAppTopBar` is a SwiftUI view that acts as a navigation bar for a screen. The view can be customized with title, left and right bar button items and with search

![image](https://github.com/tarkalabs/tarka-ui-kit-ios/assets/1251693/7c904696-040f-4686-9b38-2535890b36d9)
![image](https://github.com/tarkalabs/tarka-ui-kit-ios/assets/1251693/a22124e1-4f07-424d-9bbd-74bf470de9bb)

[Figma](https://www.figma.com/file/Jhr70c6KIeIdnK3drVkFfJ/Tarka-Kit---10-May-2023?type=design&node-id=2328-6841&mode=design&t=ioYgQsDILLHZeUhy-4)

**Usage**:

As component:

```
// With title bar
TUIAppTopBar(
  barStyle: .titleBar(
    .init(
      title: "Title",
      leftButton: leftButton)
    )
  )

// With search bar
TUIAppTopBar(
  barStyle: .search(
    TUISearchBarViewModel(
        searchItem: .init(placeholder: "Search", text: ""),
        onEditing: { _ in }
    )
  )
)
```

As view modifier:

```
view
  .customNavigationBar(
    titleBarItem: .init(
      title: title,
      leftButton: .back()
    )
  )
```