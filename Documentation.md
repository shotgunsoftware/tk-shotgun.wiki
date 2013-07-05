The Shotgun engine manages apps that can be launched from within Shotgun. Sometimes we refer to these Toolkit Apps as *Actions*. They typically appear as items on menus inside of Shotgun.

# Using Shotgun Pipeline Toolkit Actions

Actions are visible on the Shotgun Home page:

<center>
![Tank Actions](images/action1.png) 
</center>

They can also be found on the standard Shotgun context menu, which can be shown by right clicking
on an object or a selection:

<center>
![Tank Actions](images/action2.png) 
</center>

When you click on an action, processing will immediately start. Once the app has completed, a message is typically displayed with some status information, or an error message if things didn't work.

# Developing Apps for Shotgun

Developing apps that run inside of Shotgun is easy! If you are not familiar with how app development works in general, head over to the Platform documentation and read the introductory material over there. In this section we will just cover the Shotgun specific aspects of the app development process!

As of Core v0.13, you can use all the multi apps with the Shotgun Engine. Technically speaking there is little difference between the Shotgun engine and other engines. There are, however, some subtle differences:

* You will need to manually install PySide or PyQt into your standard python environment if you want to 
  execute QT based apps in the Shotgun Engine.
* It is possible in the Shotgun engine to make an action visible to a user depending on which 
  permissions group they belong to. This is useful if you want example want to add a command to 
  the Shotgun Action menu and you only want admins to see it.


A hello-world style Shotgun App, only visible to admins, would look something like this:


```python
from tank.platform import Application

class LaunchPublish(Application):
    
    def init_app(self):
        """
        Register menu items with Shotgun
        """        
        params = {
            "title": "Hello, World!",
            "deny_permissions": ["Artist"],
        }
        
        self.engine.register_command("hello_world_cmd", self.do_stuff, params)
        

    def do_stuff(self, entity_type, entity_ids):
        # this message will be displayed to the user
        self.engine.log_info("Hello, World!")
        
```

