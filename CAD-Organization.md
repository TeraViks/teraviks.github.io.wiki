In OnShape, the concepts of `Document`, `Part Studio` and `Assembly` are important. A `Document` is the thing you open when you browse the list of files owned by our team. For example, the `2025 Robot` folder (found at `Top \ 2025 Robot`) contains several documents. These are named `Swerve Module`, `Gripper`, 'Loader`, `Chassis`, `Elevator`, `Climber`, and `Full Robot`. These documents correspond to high-level, mostly independent assemblies. Each document contains zero or more `Part Studios` (for individual parts) and zero or more `Assemblies` (for representing groups of parts assembled into a unit). When a document is opened, it occupies a single tab in your web browser. You can access the part studios and assemblies included in the document by navigating the tab bar at the bottom of the OnShape window.

Here are a few rules of thumb for working with `Documents`, `Part Studios`, and `Assemblies`.

* Create one document for each (mostly) independent part of the robot.
* Consider creating a new document for assemblies that will be repeated (e.g. swerve modules)
* Each document should contain an assembly that represents the high-level component. It should be named `<document_name> Assembly`.
* All the part studios needed to create an assembly should live in the same document as the assembly.
* Assemblies **SHOULD NOT** be linked to part studios from other documents.
* Assemblies **SHOULD** be linked to the top-level assembly in other documents.
* When a part or assembly is created, you should create a version of that part or assembly.
  * When creating a version, give a brief description of changes made in this version (e.g. 'Added holes for the bearings')
* **ALWAYS** link to versions of sub-assemblies and part studios. **NEVER** link to the main version. 
* In the team project tracker on GitHub, create a task for each document
  * The description of the document should contain a path to the assembly
    * example: Top > 2025 Robot > Chassis > Chassis Assembly
  * When you have completed the task, modify the description to include the version that represents your finished work
    * example: Top > 2025 Robot > Chassis > Chassis Assembly: V2

These rules will help us build up a hierarchical structure for our total CAD Model, keep us organized, and allow multiple people to work at on the CAD model at the same time without interfering with each other. For the 2025 robot, we anticipate the following structure:

* Full Robot
  * Chassis
    * Swerve Module
  * Elevator
  * Gripper
  * Loader
  * Climber



