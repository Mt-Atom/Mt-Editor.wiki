## Control Type
```
enum controlType:
switch:0
button:1
player:2
```

## Switch Model
```
id: identifier //UUID
name: string //switch's name
type: controlType
status: bool // show switch is on or off(for button, it keeps always on)
info: string // static information for the switch. eg.: battery level
visible: bool // switch's visible. eg.: in some cases, the switches may be invisible

func operateSwitch(isOn:bool) //toggle switches
```
