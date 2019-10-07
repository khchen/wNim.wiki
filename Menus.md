# Simple Menu
## Code
Let's create a simple menu bar for our frame:
```nim
import wNim/[wApp, wFrame, wMenuBar, wMenu]

let app = App()
let frame = Frame(title="wNim Frame", size=(400, 300))
let menuBar = MenuBar(frame)

let menu = Menu(menuBar, "&File")
menu.append(wIdExit, "Quit")

frame.wEvent_Menu do (event: wEvent):
  if event.id == wIdExit:
    frame.close()

frame.center()
frame.show()
app.mainLoop()
```
**wIdExit** is wNim's [predefined id](https://khchen.github.io/wNim/wTypes.html#wId). In wNim, a menu ID can be type of of wCommandID (distinct int) or any enum type. So we can define our own enum (starting from wIdUser is suggested):

```nim
import wNim/[wApp, wFrame, wMenuBar, wMenu]

type
  MenuId = enum
    idOpen = wIdUser, idClose, idExit

let app = App()
let frame = Frame(title="wNim Frame", size=(400, 300))
let menuBar = MenuBar(frame)

let menu = Menu(menuBar, "&File")
menu.append(idExit, "Quit")

frame.wEvent_Menu do (event: wEvent):
  if event.id == idExit:
    frame.close()

frame.center()
frame.show()
app.mainLoop()
```
wEvent_Menu event is for all menu item. Since we often need different event handler for each menu id, the connect() proc for window can accept second parameter as menu id.

```nim
import wNim/[wApp, wFrame, wMenuBar, wMenu]

let app = App()
let frame = Frame(title="wNim Frame", size=(400, 300))
let menuBar = MenuBar(frame)

let menu = Menu(menuBar, "&File")
menu.append(wIdExit, "Quit")

frame.connect(wEvent_Menu, wIdExit) do ():
  frame.close()

frame.center()
frame.show()
app.mainLoop()
```

Or the simplest way, use the dot as syntax sugar:
```nim
import wNim/[wApp, wFrame, wMenuBar, wMenu]

let app = App()
let frame = Frame(title="wNim Frame", size=(400, 300))
let menuBar = MenuBar(frame)

let menu = Menu(menuBar, "&File")
menu.append(wIdExit, "Quit")

frame.wIdExit do ():
  frame.close()

frame.center()
frame.show()
app.mainLoop()
```

We may specify wIdAny(-1) to let wNim assign an unused identifier to it automatically. In this case, using wMenuItem.getId() or wMenuItem.id() to get the real id:

```nim
import wNim/[wApp, wFrame, wMenuBar, wMenu]

let app = App()
let frame = Frame(title="wNim Frame", size=(400, 300))
let menuBar = MenuBar(frame)

let menu = Menu(menuBar, "&File")
let item = menu.append(wIdAny, "Quit") # wMenu.append() returns a wMenuItem object.
 
frame.connect(item.id) do ():
  frame.close()

frame.center()
frame.show()
app.mainLoop()
```

## Screenshot
![Image](https://user-images.githubusercontent.com/5612339/66262991-c9de5e80-e81d-11e9-96fd-70dddfa4549c.png)

# Advanced Menu

## Code
To get information or modify a menu item, we can use the [wMenuItem](https://khchen.github.io/wNim/wMenuItem.html) object returned from wMenu.append(). 
We can also access them through the [wMenuBase](https://khchen.github.io/wNim/wMenuBase.html)(wMenu or wMenuBar) and given id.

```nim
import wNim/[wApp, wFrame, wMenuBar, wMenu, wMessageDialog]

type
  MenuID = enum
    idExit = wIdUser
    idCheck, idRadio1, idRadio2, idSubmenuItem

let app = App()
let frame = Frame(title="wNim Frame", size=(400, 300))
let menuBar = MenuBar(frame)

let submenu = Menu()
submenu.append(idSubmenuItem, "Submenu Item")

let menu = Menu(menuBar, "&File")
menu.appendCheckItem(idCheck, "Check Item").check()
menu.appendSeparator()
menu.appendRadioItem(idRadio1, "Radio Item 1").check()
menu.appendRadioItem(idRadio2, "Radio Item 2")
menu.appendSeparator()
menu.appendSubMenu(submenu, "&Submenu")
menu.appendSeparator()
menu.append(idExit, "Quit")

frame.wEvent_Menu do (event: wEvent):
  if event.id == idExit:
    frame.close()
  else:
    var msg = menuBar.getText(event.id) & " clicked\n"
    msg.add "isChecked: " & $menuBar.isChecked(event.id)

    MessageDialog(frame, msg, "MessageDialog").display()

frame.center()
frame.show()
app.mainLoop()
```

## Screenshort
![Image](https://user-images.githubusercontent.com/5612339/66354543-b48d3f80-e997-11e9-8edc-0f28ca67cae4.png)

# Context Menu

## Code
Handle wEvent_ContextMenu message and call popupMenu() to achieve the context menu:

```nim
import wNim/[wApp, wFrame, wMenuBar, wMenu]

type
  MenuID = enum
    idExit = wIdUser
    idCheck, idRadio1, idRadio2, idSubmenuItem

let app = App()
let frame = Frame(title="wNim Frame", size=(400, 300))
let menuBar = MenuBar(frame)

let submenu = Menu()
submenu.append(idSubmenuItem, "Submenu Item")

let menu = Menu(menuBar, "&File")
menu.appendCheckItem(idCheck, "Check Item").check()
menu.appendSeparator()
menu.appendRadioItem(idRadio1, "Radio Item 1").check()
menu.appendRadioItem(idRadio2, "Radio Item 2")
menu.appendSeparator()
menu.appendSubMenu(submenu, "&Submenu")
menu.appendSeparator()
menu.append(idExit, "Quit")

frame.idExit do ():
  frame.close()

frame.wEvent_ContextMenu do ():
  frame.popupMenu(menu)

frame.center()
frame.show()
app.mainLoop()
```

## Screenshot
![Image](https://user-images.githubusercontent.com/5612339/66355047-595c4c80-e999-11e9-8640-7c8d6ec1636b.png)

