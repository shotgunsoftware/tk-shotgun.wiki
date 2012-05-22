
The Shotgun engine establishes a link between **Tank Action** entities in Shotgun and apps in Tank.

Tank Actions are visible on the shotgun Home page:

<center>
![Tank Actions](images/action1.png) 
</center>

They can also be found on the standard Shotgun context menu, which can be shown by right clicking
on an object or a selection:

<center>
![Tank Actions](images/action2.png) 
</center>

Behind the scenes, the various alternatives displayed are controlled via a special `TankAction`
entity in Shotgun:

<center>
![Tank Actions](images/actions.png) 
</center>

Any entries in this list will be potentially displayed and can be executed in tank based on the 
following criteria:

* The **Tank Action Name** needs to be the name of a Tank App that is installed as part of this engine.
* The **Description** will be the text shown on the menu in Shotgun.
* The **Supported Entity Types** allows you to control for which entity types the item should be 
  displayed. This is on the form of a comma separated string.
* If the App is capable of handling multiple items at the same time, you can tick the **Supports
  Multiple Selection** option. This is useful if you for example want to create multiple folders on 
  disk easily.

In addition to the above, there are more fields that can be controlled:

* Three boolean fields control the platform (Linux, Windows, Mac) on which the action should be 
  displayed. Since each Tank Action is connected to a script that runs on the local computer,
  the script may not necessarily function or even be installed on all platforms. Note that an 
  action can effectively be disabled by unticking all these checkboxes.
* A **Deny Permission Roles** field lets you control who gets to execute the action. For example,
  for folder creation, it may make sense to put `Artist` in the Deny Permission Roles field. This 
  way, only admins and managers can create folders for shots and assets.

The TankActions are typically auto-created whenever an App is being associated with a Project.

    
