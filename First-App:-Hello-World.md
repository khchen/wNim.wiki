# Code
```nim
import wNim

# import submodules one by one can speed up compilation time
# import wNim/[wApp, wFrame, wPanel, wStaticText]

let app = App()
let frame = Frame(title="wNim Frame")
let panel = Panel(frame)
let label = StaticText(panel, label="Hello World")

label.center() # Center label window in parent's client area
frame.center() # Center frame window in screen
frame.show() # A frame is hidden on creation by default.

app.mainLoop()
```

# Screenshot
![image2](https://user-images.githubusercontent.com/5612339/66239720-36c5fb80-e72d-11e9-94cc-93a55fc3ba9b.png)
