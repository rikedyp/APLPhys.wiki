# MiPhys
A [MiServer](http://miserver.dyalog.com)-based GUI for APLPhys simulations.

# Usage
Download [MiServer](https://github.com/Dyalog/MiServer/archive/miserver.dyalog.com.zip)  
Unzip and load miserver.dws in Dyalog  
Set the APLPhys global path in **Code/APLPhysServer.dyalog**  
  the default is ```APLPhysPath←'C:\Users\rpark\Documents\APL\Projects\APLPhys\APLPhys'```
```APL
      Start'path/to/APLPhys/MiPhys' ⍝ Start the MiSite
```      