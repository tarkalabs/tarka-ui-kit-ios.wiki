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
Floating action button with customisable sizes, colors and icons.

![TUIFloatingActionButton](https://github.com/tarkalabs/tarka-ui-kit-ios/assets/1251693/d51cc4cd-c84e-46f3-9d3a-7ffde770f49a)

### TUIIconButton
Buttons containing only icons, to be used in toolbars and other places where space is a premium.

![TUIIconButton](https://github.com/tarkalabs/tarka-ui-kit-ios/assets/1251693/2d46595a-0686-4526-9efc-2456edda24fc)

### TUIInputField
Component for text input, with a title and multiple configuration options - including trailing action buttons, focus highlighting, error or other helper text, and more.

![TUIInputField](https://github.com/tarkalabs/tarka-ui-kit-ios/assets/1251693/b455d35a-581b-4f84-b82c-331c9f8bd31d)

### TUIMobileOverlayMenu / TUIMenuItem
`TUIMobileOverlayMenu` can be used to display semi-modal menus. Use `TUIMenuItem` for individual menu options.

![TUIMobileOverlayItem](https://github.com/tarkalabs/tarka-ui-kit-ios/assets/1251693/82f53512-c4f6-45de-b5a5-5d1bf2860896)

### TUINavigationRow
Depicts items that navigate to other screens when tapped.

![TUINavigationRow](https://github.com/tarkalabs/tarka-ui-kit-ios/assets/1251693/88a78f68-716d-48e1-8b93-1240f8ef915a)


### TUIMobileButtonBlock
`TUIMobileButtonBlock` is a component that shows TUIButtons in a horizontal stack. The view can be customized with different styles, to configure the position of buttons, and its width

![TUIMobileButtonBlock](https://github.com/tarkalabs/tarka-ui-kit-ios/assets/1251693/924a13b6-797c-4109-87bd-3ea9d2cd4569)


### TUIMobileOverlayFooter
Use `TUIMobileOverlayFooter` to display a list of actions at the bottom of an overlay. You can add any number of actions to the footer using the `OverlayFooterActionBuilder` closure. Each action is represented by an `TUIOverlayFooterAction` object, which contains an icon and a closure to be executed when the action is tapped.

![TUIMobileOverlayFooter](https://github.com/tarkalabs/tarka-ui-kit-ios/assets/1251693/c2803180-fefe-4d65-8126-5d84a6387be1)


### TUIMobileOverlayHeader
Use `TUIMobileOverlayFooter` to display the title at the top of an overlay. 

![TUIMobileOverlayHeader](https://github.com/tarkalabs/tarka-ui-kit-ios/assets/1251693/abd31019-809f-423b-8197-aaf9c557cf05)

### TUIRadioButton / TUIRadioRow
When presenting the user with multiple choices requiring a single selection, TUIRadioRow can be used.

![TUIRadioRow](https://github.com/tarkalabs/tarka-ui-kit-ios/assets/1251693/b6180263-95db-455c-9665-b94790c00397)


### TUISearchBar
`TUISearchBar` is a SwiftUI view that used for search in a navigation bar. The view can be customized with placeholder, back and right bar button items

![TUISearchBar](https://github.com/tarkalabs/tarka-ui-kit-ios/assets/1251693/8020b6ad-5f37-47a0-af60-75300cb37a40)


### TUISelectionCard
`TUISelectionCard` is a  container view that displays title and description with selection color

![TUISelectionCard](https://github.com/tarkalabs/tarka-ui-kit-ios/assets/1251693/2e6d2af5-92ff-4890-9ba0-f9fd8286cca1)

### TUISnackBar
A view that displays a message for a brief period of time and then disappears automatically. Use a snackbar to display a brief message at the bottom of the screen. Snackbars appear above all other elements on screen and only one can be displayed at a time.

![TUISnackBar](https://github.com/tarkalabs/tarka-ui-kit-ios/assets/1251693/75c82d85-f1ae-40d7-8c4f-accf22ce5135)

### TUITab
![TUITab](https://github.com/tarkalabs/tarka-ui-kit-ios/assets/1251693/69ab66d9-f236-4a1b-b0d5-0a5d22d76976)

### TUITabBar
A custom TabBar view that displays a list of tabs with a selection indicator. The TUITabBar view takes an array of tabs and a binding to a selected tab. The selected tab is highlighted with a selection indicator.

![TUITabBar](https://github.com/tarkalabs/tarka-ui-kit-ios/assets/1251693/601dc6d7-9285-4239-b287-ce14b6f006fd)

### TUITableCell
`TUITableCell` can be used to display items in a grid-like manner.

![TUITableCell](https://github.com/tarkalabs/tarka-ui-kit-ios/assets/1251693/3a00b9b2-d91e-4562-86ee-30e46cda673a)

### TUITag
Useful for showing contextual information that is read-only.

![TUITag](https://github.com/tarkalabs/tarka-ui-kit-ios/assets/1251693/c92e2f3f-3f38-4647-b412-a1eefdb5ed37)


### TUITextRow
`TUITextRow` is a SwiftUI view that displays a title and an optional description in a vertical stack. The view can be customized with different styles, such as displaying only the title or displaying both the title and description.

![TUITextRow](https://github.com/tarkalabs/tarka-ui-kit-ios/assets/1251693/f0cc1db8-42ff-4637-804b-a3a991e8c1de)


### TUIToggleSwitch
Customised switch control matching the Tarka UI Kit theme, with enabled and disabled styles

![TUISwitch](https://github.com/tarkalabs/tarka-ui-kit-ios/assets/1251693/66220299-cba4-4f7d-aa3e-1898b9d10baf)


