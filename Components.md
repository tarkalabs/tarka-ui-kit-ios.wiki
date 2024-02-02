### TUIAppTopBar
`TUIAppTopBar` is a SwiftUI view that acts as a navigation bar for a screen. The view can be customized with title, left and right bar button items and with search

![TUIAppTopBar](https://github.com/tarkalabs/tarka-ui-kit-ios/assets/1251693/2cfe6d84-08a0-445d-8a66-fcb24836bc61)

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

### TUIAttachmentUpload
Represent file and document attachments with `TUIAttachmentUpload`. Supports title, image preview and actions to download and delete attachments.

![TUIAttachmentUpload](https://github.com/tarkalabs/tarka-ui-kit-ios/assets/1251693/7d56f974-8b98-4164-9a81-f959b4553d6c)

### TUIAvatar
Displays user avatar pics or initials.

![TUIAvatar](https://github.com/tarkalabs/tarka-ui-kit-ios/assets/1251693/e7af0edf-77cc-4314-90df-587ae6055bbe)

### TUIBadge
A view that displays a badge with an optional count. The badge is a pill shape with a background color of error and a text color of onError. The count is displayed in the center of the badge and is optional. 

Can be used standalone, or as a view modifier to apply a badge on any view.

![TUIBadge](https://github.com/tarkalabs/tarka-ui-kit-ios/assets/1251693/7a7bf7d5-dfcd-4e2f-9b1e-e530748beebd)

### TUIButton
Buttons with a variety of styles and sizes.

![TUIButton](https://github.com/tarkalabs/tarka-ui-kit-ios/assets/1251693/0ea03d98-b690-424e-b3ef-32cf9506dfb8)

### TUICheckBox
Component that displays a title and optional description, with a checkbox. Useful for displaying in lists with selectable items.

![TUICheckBox](https://github.com/tarkalabs/tarka-ui-kit-ios/assets/1251693/736e1ad3-2932-4145-9187-fd9d18c7ce03)

### TUIChip
Small button-like component, useful for displaying contextual information.

![TUIChip](https://github.com/tarkalabs/tarka-ui-kit-ios/assets/1251693/11cf45c1-41f4-4877-9ace-9027eb211820)

### TUIDivider
Display a divider in either horizontal or vertical orientation, with specified padding.

![TUIDivider](https://github.com/tarkalabs/tarka-ui-kit-ios/assets/1251693/0ec91999-fa0a-49ac-b82e-47e28ee2eaf7)

### TUIDraggableCard
Component with a built-in drag handle, that can be used to contain components meant to be dragged, such as for re-ordering.

![TUIDraggableCard](https://github.com/tarkalabs/tarka-ui-kit-ios/assets/1251693/eb67b718-7faa-48f9-91fe-9e22b7daadc0)

### TUIEmailField
Displays email addresses for use in email form to/cc fields.

![TUIEmailField](https://github.com/tarkalabs/tarka-ui-kit-ios/assets/1251693/ac63255c-882a-49bd-ae91-17cdafb040a6)

### TUIEmailSubjectField
Useful for entering email subject lines.

![TUIEmailSubjectField](https://github.com/tarkalabs/tarka-ui-kit-ios/assets/1251693/287cefb3-9153-4e06-b1c4-2785d355cf4e)

### TUIFloatingActionButton

### TUIIconButton
Buttons containing only icons, to be used in toolbars and other places where space is a premium.

### TUIInputField
Component for text input, with a title and multiple configuration options - including trailing action buttons, focus highlighting, error or other helper text, and more.

### TUIMenuItem
Component for displaying options for selection in a `TUIMobileOverlayMenu`

### TUINavigationRow
Depicts items that navigate to other screens when tapped.

### TUIMobileButtonBlock
`TUIMobileButtonBlock` is a component that shows TUIButtons in a horizontal stack. The view can be customized with different styles, to configure the position of buttons, and its width

### TUIMobileOverlayFooter
Use `TUIMobileOverlayFooter` to display a list of actions at the bottom of an overlay. You can add any number of actions to the footer using the `OverlayFooterActionBuilder` closure. Each action is represented by an `TUIOverlayFooterAction` object, which contains an icon and a closure to be executed when the action is tapped.

### TUIMobileOverlayHeader
Use `TUIMobileOverlayFooter` to display the title at the top of an overlay. 

### TUIMobileOverlayMenu
`TUIMobileOverlayMenu` can be used to display semi-modal menus. Use `TUIMenuItem` for individual menu options.

### TUIRadioButton / TUIRadioRow
When presenting the user with multiple choices requiring a single selection, TUIRadioRow can be used.

### TUISearchBar
`TUISearchBar` is a SwiftUI view that used for search in a navigation bar. The view can be customized with placeholder, back and right bar button items

### TUISelectionCard
`TUISelectionCard` is a  container view that displays title and description with selection color

### TUISnackBar
A view that displays a message for a brief period of time and then disappears automatically. Use a snackbar to display a brief message at the bottom of the screen. Snackbars appear above all other elements on screen and only one can be displayed at a time.

### TUIStatusIndicator
Component to indicate the online/offline status of a user

### TUITab


### TUITabBar
A custom TabBar view that displays a list of tabs with a selection indicator. The TUITabBar view takes an array of tabs and a binding to a selected tab. The selected tab is highlighted with a selection indicator.

### TUITableCell
`TUITableCell` can be used to display items in a grid-like manner

### TUITag


### TUITextRow
`TUITextRow` is a SwiftUI view that displays a title and an optional description in a vertical stack. The view can be customized with different styles, such as displaying only the title or displaying both the title and description.

### TUIToggleRow
