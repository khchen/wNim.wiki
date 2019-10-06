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

## Screenshot
![Image](https://user-images.githubusercontent.com/5612339/66262991-c9de5e80-e81d-11e9-96fd-70dddfa4549c.png)
