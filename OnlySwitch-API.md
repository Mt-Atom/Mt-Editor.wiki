## Control Type
```
enum control type:
switch:0
button:1
player:2
```

## Switch Model
```
status: bool // show switch is on or off(for button, it keeps always on)
info: string // static information for switches. eg.: battery level
visible: bool // switches' visible. eg.: in some cases, the switches may be invisible

func operateSwitch(isOn:bool) //toggle switches
```
