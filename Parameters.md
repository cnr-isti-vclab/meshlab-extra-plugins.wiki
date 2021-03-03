**Work in Progress**

Each action of a MeshLab plugin may require some input parameters to be executed.

MeshLab uses the generic class `RichParameter` to describe a parameter. MeshLab provides the following types of RichParameters:

[list: todo]
- RichInt
- RichFloat...


Regardless its actual type, each RichParameter has the following members that are used for GUI and batch processing:

- Name
- Description