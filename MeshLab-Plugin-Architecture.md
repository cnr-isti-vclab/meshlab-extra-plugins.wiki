## Introduction

MeshLab is composed of the following components:

-  **meshlab**: the actual MeshLab application which contains rendering and GUI functionalities;
-  **meshlab-plugins**: a large set of independent plugins;
-  **meshlab-common**: a library that provides common functionalities.

MeshLab plugins actually implement all the functionalities of meshlab: from loading the many different file formats, to simple filtering like cleaning and smoothing algorithms to complex interactive tools that directly act over the mesh under the control of the user like the painting tools or the alignment subsystem.

Each plugin focuses only on the functionality that implements, without taking care about GUI and (with the exception of some plugins types) rendering.

To develop a plugin is quite easy: you just need to inherit from a C++ abstract class and implement some member functions that are required to make the plugin functional. The abstract class that needs to be inherited depends on the type of the plugin that you want to implement.

Right now, MeshLab provides six types of plugins:

- **Filter** plugin: this is the most common (and easy to implement) type of plugin. Filter plugins allow to create or process one or multiple meshes in MeshLab. All the filters listed in the `Filters` menu of MeshLab are implemented in one of the loaded plugins;
- **IOMesh** plugin: this type of plugin allows to add one or more supported file formats for loading/saving meshes into MeshLab;
- **Edit** plugin: allows interacive editing of the mesh. All the edit plugins are listed in the `Edit` menu of MeshLab;
- **IORaster** plugin: this type of plugin allows to add one or more supported file formats for loading rasters into MeshLab;
- **Decorate** plugin: this type of plugin allows to render read-only decorators about meshes or any other object; All the decorators are listed inside the `Render` menu. The only exception is the `Shaders` submenu, which is populated by `Render` plugins;
- **Render** plugin: allows to customize some rendering process of a mesh model (e.g. with openGL shaders).

## Plugins Abstract Classes

![Plugin Diagram](img/class-diagram.png)

