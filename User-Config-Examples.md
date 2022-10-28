# User Config Examples

## Basic workspace switching
```ahk

; Hide windows when switching workspaces (faster than playing minimize animation)
WindowHidingBehaviour("hide")

!+1::
MoveToWorkspace(0)
return
!1::
FocusWorkspace(0)
return

; etc

; if things get buggy, often a retile will fix it
!+r::
Retile()
return
```

[Full Config](https://gist.github.com/QuinnCiccoretti/d22230303ad08f6247dfce48d46d9914)