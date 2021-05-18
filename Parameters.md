Each action of a MeshLab plugin may require some input parameters to be executed. Parameters are generally given by the user through the *Plugin Dialog*:

![plugin_dialog_example](img/plugin_dialog_example.png)

For example, in the dialog shown above, the plugin takes three parameters: Internal Radius, External Radius and Sides.

Parameters may have different types, and their type is used both to select the type of value that can be stored and to select the widget that will be shown when the plugin dialog is shown.

MeshLab uses the generic class `RichParameter` to describe a parameter. Regardless its actual type, each `RichParameter` has the following members that are used both for GUI and batch processing:

- **Name**: the name is used as identifier in the code of the plugin, and as *parameter name* for PyMeshLab; it should be an unique string that follows the [python variable naming convention](https://visualgit.readthedocs.io/en/latest/pages/naming_convention.html#instance-variables); *this member is not shown anywhere in the plugin dialog*;
- **Field Description**: the name of the variable that will be shown in the GUI of MeshLab; it should be a short explicative human readable name string; in the example above, the Field Description of the first parameter is "Internal Radius";
- **Tooltip**: a description string of the parameter, that will be shown as a tooltip in the GUI of MeshLab and as a description of the parameter in the [list of filters in the PyMeshLab documentation](https://pymeshlab.readthedocs.io/en/latest/filter_list.html#); it should be as much detailed as possible.

MeshLab provides the following types of RichParameters:

### RichBool
It can assume just `true` or `false` values. MeshLab will show this type of parameter as a checkbox.

Example:

![RichBool](img/RichBool.png)

### RichInt
It can assume an integer value. MeshLab will show this type of parameter as a textbox that accepts only integers.

Example:

![RichInt](img/RichInt.png)

### RichFloat
It can assume a floating point value. MeshLab will show this type of parameter as a textbox that accepts only floating point values.

Example:

![RichFloat](img/RichFloat.png)

### RichString
It can assume a string value. MeshLab will show this type of parameter as a textbox.

Example:

![RichString](img/RichString.png)

### RichEnum
It can assume a predefined finite set of possible values. MeshLab will show this type of parameter as a combo box that allows to select just one of the possible values.

Example:

![RichEnum](img/RichEnum.png)

### RichPoint3f
It can assume a 3D vector of floating point values. MeshLab will show this type of parameter as a triplet textboxes that accept only floating point values, and a combo box that allows the user to get the input value from some different sources.

Example:

![RichPoint3f](img/RichPoint3f.png)

### RichColor
It can assume a Color. MeshLab will show this type of parameter with the hex value of the color and a box showing the color relative to the value. This box, if clicked, allow the user to select the color with the proper system widget.

Example:

![RichColor](img/RichColor.png)

### RichMesh
It can "point" to one of the meshes currently loaded. MeshLab will show this type of parameter with a combo box that allows to select one of the meshes by their name.

Example:

![RichMesh](img/RichMesh.png)

### RichAbsPerc
It can assume a floating point value, but this value is a percentage w.r.t. some property of a mesh. MeshLab will show this type of parameter with two spin boxes: one with the world unit value, and one with the percentage value. Both these spin boxes are bounded, and when one is set by the user, the other one is automatically updated.

Example:

![RichAbsPerc](img/RichAbsPerc.png)

### RichDynamicFloat
It can assume a floating point value, but this value is bounded between two values. MeshLab will show this type of parameter with a textbox that allows (bounded) floating point values and a slider. When one is set by the user, the other one is automatically updated.

Example:

![RichDynamicFloat](img/RichDynamicFloat.png)

### RichOpenFile
It can assume the path of a file that is going to be loaded. MeshLab will show this type of parameter with a textbox and a button that allows to show a system open file dialog.

Example:

![RichOpenFile](img/RichOpenFile.png)

### RichSaveFile
It can assume the path of a file that is going to be saved. MeshLab will show this type of parameter with a textbox and a button that allows to show a system save file dialog.

Example:

![RichSaveFile](img/RichSaveFile.png)

### RichMatrix44f
It can assume a 4x4 matrix of floating point values. MeshLab will show this type of parameter with a series of 4x4 textboxes, and two utility buttons that allows to import the Matrix from the current layer or from the clipboard.

Example:

![RichMatrix44f](img/RichMatrix44f.png)

### RichShotf
It represents a shot of a camera. MeshLab will show this type of parameter with a combo box that allows the user to selecto from where take the shot, and a button to get the shot.

Example:

![RichShotf](img/RichShotf.png)
