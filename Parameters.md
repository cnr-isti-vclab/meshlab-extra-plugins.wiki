Each action of a MeshLab filter plugin may require some input parameters to be executed. Parameters are generally given by the user through the *Plugin Dialog*:

![plugin_dialog_example](img/plugin_dialog_example.png)

For example, in the dialog shown above, the filter takes three parameters: Internal Radius, External Radius and Sides.

Parameters may have different types, and their type is used both to select the type of value that can be stored and to select the widget that will be shown when the plugin dialog is shown.

MeshLab uses the generic class `RichParameter` to describe a parameter. Regardless its actual type, each `RichParameter` has the following members that are used both for GUI and batch processing:

- **Name**: the name is used as identifier in the code of the plugin, and as *parameter name* for PyMeshLab; it should be an unique string that follows the [python variable naming convention](https://visualgit.readthedocs.io/en/latest/pages/naming_convention.html#instance-variables); *this member is not shown anywhere in the plugin dialog*;
- **Default Value**: the default value set to the parameter; the type of this member depends on the `RichParameter` type.
- **Field Description**: the name of the variable that will be shown in the GUI of MeshLab; it should be a short explicative human readable name string; in the example above, the Field Description of the first parameter is "Internal Radius";
- **Tooltip**: a long description string of the parameter, that will be shown as a tooltip in the GUI of MeshLab and as a description of the parameter in the [list of filters in the PyMeshLab documentation](https://pymeshlab.readthedocs.io/en/latest/filter_list.html#); it should be as much detailed as possible, and it supports HTML tags.

MeshLab provides a set of RichParameters types. Depending of its type, a `RichParameter` may also have some other members. Check it on the following list:

### RichBool
It can assume just `true` or `false` values. MeshLab will show this type of parameter as a checkbox.

Example GUI:

![RichBool](img/RichBool.png)

Example of C++ `RichBool` instantiation:
```
RichBool param("strict_selection", true, "Strict Selection", "*long description...*");
```

### RichInt
It can assume an integer value. MeshLab will show this type of parameter as a textbox that accepts only integers.

Example GUI:

![RichInt](img/RichInt.png)

Example of C++ `RichInt` instantiation:
```
RichInt param("num_neighbors", 32, "Number of neighbors", "*long description...*");
```

### RichFloat
It can assume a floating point value. MeshLab will show this type of parameter as a textbox that accepts only floating point values.

Example GUI:

![RichFloat](img/RichFloat.png)

Example of C++ `RichFloat` instantiation:
```
RichFloat param("internal_radius", 0.5, "Internal Radius", "*long description...*");
```

### RichString
It can assume a string value. MeshLab will show this type of parameter as a textbox.

Example GUI:

![RichString](img/RichString.png)

Example of C++ `RichString` instantiation:
```
RichString param("cond_selection", "(q < 0)", "boolean function", "*long description...*");
```

### RichEnum
It can assume a predefined finite set of possible values. MeshLab will show this type of parameter as a combo box that allows to select just one of the possible values.

Example GUI:

![RichEnum](img/RichEnum.png)

Example of C++ `RichEnum` instantiation:
```
RichEnum param("filtering", 0, QStringList("Alpha Complex", "Alpha Shape"), "Get:", "*long description...*");
```

The second parameter represents the default enum value, and the third parameter is a `QStringList` containing all the possible values of the enumeration as strings.

### RichPoint3f
It can assume a 3D vector of floating point values. MeshLab will show this type of parameter as a triplet textboxes that accept only floating point values, and a combo box that allows the user to get the input value from some different sources.
The C++ default value is of type `Point3m`, which is the type used by MeshLab to define 3D Points.

Example GUI:

![RichPoint3f](img/RichPoint3f.png)

Example of C++ `RichPoint3f` instantiation:
```
RichPoint3f param("start_point", Point3m(0,0,0), "Starting point", "*long description...*");
```

### RichColor
It can assume a Color. MeshLab will show this type of parameter with the hex value of the color and a box showing the color relative to the value. This box, if clicked, allow the user to select the color with the proper system widget.
The C++ default value is of type `QColor`, which is the type used by Qt to define colors.

Example GUI:

![RichColor](img/RichColor.png)

Example of C++ `RichColor` instantiation:
```
RichColor param("background_color", QColor(50, 50, 50), "Image Background Color", "*long description...*");
```

### RichMesh
It can "point" to one of the meshes currently loaded. MeshLab will show this type of parameter with a combo box that allows to select one of the meshes by their name.
The C++ default value is of type `int`, and it is the `id` of the mesh inside the `MeshDocument`.

Example GUI:

![RichMesh](img/RichMesh.png)

Example of C++ `RichMesh` instantiation:
```
RichMesh param("first_mesh", 0, "First Mesh", "*long description...*");
```

### RichAbsPerc
It can assume a floating point value, but this value is a percentage w.r.t. some property of a mesh. MeshLab will show this type of parameter with two spin boxes: one with the world unit value, and one with the percentage value. Both these spin boxes are bounded, and when one is set by the user, the other one is automatically updated.

Example GUI:

![RichAbsPerc](img/RichAbsPerc.png)

Example of C++ `RichAbsPerc` instantiation:
```
RichAbsPerc param("alpha", bbox_diag/100, 0, bbox_diag, "Alpha value", "*long description...*");
```

Second, third and fourth parameters are absolute values, respectively:
- default value;
- minimum value assignable to the parameter;
- minimum value assignable to the parameter.

In the example, the default value if `1/100` of the bounding box diagonal, the minimum value is 0 and the maximum value is the bounding box diagonal.

### RichDynamicFloat
It can assume a floating point value, but this value is bounded between two values. MeshLab will show this type of parameter with a textbox that allows (bounded) floating point values and a slider. When one is set by the user, the other one is automatically updated.

Example GUI:

![RichDynamicFloat](img/RichDynamicFloat.png)

Example of C++ `RichDynamicFloat` instantiation:
```
RichDynamicFloat param("probability", 0.8, 0.0, 1.0, "Probability", "*long description...*");
```

Second, third and fourth parameters are respectively:
- default value;
- minimum value assignable to the parameter;
- minimum value assignable to the parameter.

### RichOpenFile
It can assume the path of a file that is going to be loaded. MeshLab will show this type of parameter with a textbox and a button that allows to show a system open file dialog.

Example GUI:

![RichOpenFile](img/RichOpenFile.png)

Example of C++ `RichOpenFile` instantiation:
```
RichOpenFile param("camera_file", "", QStringList("All Project Files (*.out *.xml);;"), "Choose the camera file to be imported", "*long description...*");
```

The second parameter is the default directory or path of the file, and the third parameter is a `QStringList` containing all the supported file formats that can be imported.

### RichSaveFile
It can assume the path of a file that is going to be saved. MeshLab will show this type of parameter with a textbox and a button that allows to show a system save file dialog.

Example GUI:

![RichSaveFile](img/RichSaveFile.png)

Example of C++ `RichSaveFile` instantiation:
```
RichSaveFile param("image_file", "gpu_generated_image.png", "*.png", "Base Image File Name", "*long description...*");
```

The second parameter is the default name of the file, and the third parameter is file format(s) that can be saved.

### RichMatrix44f
It can assume a 4x4 matrix of floating point values. MeshLab will show this type of parameter with a series of 4x4 textboxes, and two utility buttons that allows to import the Matrix from the current layer or from the clipboard.
The C++ default value is of type `Matrix44m`, which is the type used by MeshLab to define 4x4 matrices.

Example GUI:

![RichMatrix44f](img/RichMatrix44f.png)

Example of C++ `RichMatrix44f` instantiation:
```
RichMatrix44f param("matrix", Matrix44m::Identity(), "Matrix:", "*long description...*");
```

### RichShotf
It represents a shot of a camera. MeshLab will show this type of parameter with a combo box that allows the user to selecto from where take the shot, and a button to get the shot.
The C++ default value is of type `Shotm`, which is the type used by MeshLab to define shots.

Example GUI:

![RichShotf](img/RichShotf.png)

Example of C++ `RichShotf` instantiation:
```
RichShotf param("new_shot", Shotm(), "New shot", "*long description...*");
```
