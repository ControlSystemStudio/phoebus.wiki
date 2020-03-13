Display Builder Script Compatibility
====================================

Scripts allow BOY or Display Builder panels to perform nearly arbitrary functions
which would ordinarily require a separate application.
At the same time, each script is in fact a (small) application, implemented
based on the BOY or Display Builder API.

Like any application code, a script needs to be updated as the API changes.
A script implemented for BOY will need to be rewritten for the Display Builder.
Check the Display Builder examples under `script_util` for hints on porting
scripts. 

Below are some specific script porting hints.


Imports
-------

These imports are patched automatically when opening `*.opi` files,
but to avoid the associated warning best replace

```
from org.csstudio.opibuilder.scriptUtil import PVUtil
from org.csstudio.opibuilder.scriptUtil import ScriptUtil
```
with
```
from org.csstudio.display.builder.runtime.script import PVUtil
from org.csstudio.display.builder.runtime.script import ScriptUtil
```


Debugging Scripts
-----------------

You can now simply
```
print "Whatever"
```
in a script, and the output appears in the console where Phoebus was started.
You can also open the `Debug`, `Error Log` application to see these console messages.


Widget Properties
-----------------

Scripts are invoked with `widget` set to the Widget to which the script is attached.
Compared to BOY, this `widget` is now a Display Builder widget with very different API.
About the only common method is

```
# Assume script is attached to a Label
widget.setPropertyValue("text", "Hello!")
```

Many widgets have the same property names, but you will need to check for each widget.


Read, write PVs
---------------

Widgets are invoked with `pvs[]` set to the script's PVs.
The `PVUtil` is very similar, no change to for example
```
value = PVUtil.getDouble(pvs[0])
```

To write a value to the PV, use
```
pvs[0].write(3.14)
pvs[1].write("String PV")
```


Opening Displays
----------------

Replace
```
replace = 1
ScriptUtil.openOPI(widget, "SomeDisplay.opi", replace, MacrosInput(LinkedHashMap(), True))
```
with
```
ScriptUtil.openDisplay(widget, "SomeDisplay.bob", "REPLACE", None)
```

If you need to pass macros, you can pass a plain Python map.


Message Boxes, UI interactions
------------------------------

BOY scripts sometimes used SWT or JFace to open dialog boxes.
The Display Builder uses JavaFX graphics, and the scripts run in background threads,
so if you need to directly call JavaFX, you need to do this via `Platform.runLater(...)`.

The `ScriptUtil` has helpers for common dialogs:
```
if ScriptUtil.showConfirmationDialog(widget, "Are you sure?"):
    ScriptUtil.showMessageDialog(widget, "OK then!")
```


Table Widgets
-------------

| BOY                      | Display Builder                 |
| ------------------------ | ------------------------------- |
| setColumnsCount(2)       | (just set headers)              |
| setColumnHeaders([ "A", "B" ]) | setHeaders([ "A", "B" ])  |
| setContent(list_of_rows) | setValue(list_of_rows)  |
| setCellBackground(row, col, ColorFontUtil.getColorFromRGB(r, g, b)) | setCellColor(row, column, WidgetColor(r, g, b)) |


BOY tables required attaching an `ITableSelectionChangedListener`
when you want to track table selections.

The Display Builder table has a `selection_pv` property.
It writes information about the currently selected table cells
to that PV as a `VTable`, and you can then trigger a script
by changes in that PV.
See "Table" in example displays.

