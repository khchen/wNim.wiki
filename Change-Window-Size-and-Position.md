# Code
Specify on creation:
```nim
import wNim/[wApp, wFrame, wPanel, wStaticText]

let app = App()
let frame = Frame(title="wNim Frame", size=(400, 300))
let panel = Panel(frame)
let label = StaticText(panel, label="Hello World", pos=(50, 50))

echo frame.getSize()

frame.center()
frame.show()
app.mainLoop()
```

Specify after creation:
```nim
import wNim/[wApp, wFrame, wPanel, wStaticText]

let app = App()
let frame = Frame(title="wNim Frame")
let panel = Panel(frame)
let label = StaticText(panel, label="Hello World")

frame.setSize(400, 300)
label.setPosition(50, 50)

# Here we can also use wSize, wPoint tuple:
# frame.setSize((400, 300))
# label.setPosition((50, 50))

echo frame.getSize() # returns a wSize tuple

frame.center()
frame.show()
app.mainLoop()
```

For every methods in format of ```proc setXXXX(self: Class, x: Type)``` or ```proc getXXXX(self: Class): Type```, 
We can write it in this way:

```nim
import wNim/[wApp, wFrame, wPanel, wStaticText]

let app = App()
let frame = Frame(title="wNim Frame")
let panel = Panel(frame)
let label = StaticText(panel, label="Hello World")

frame.size = (400, 300)
label.position = (50, 50)

echo frame.size

frame.center()
frame.show()
app.mainLoop()
```

# Output
    (width: 400, height: 300)

# Screenshot
![image](https://user-images.githubusercontent.com/5612339/66240757-282d1380-e730-11e9-94bf-c39292acef6f.png)

