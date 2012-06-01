The Shotgun engine manages apps that can be launched from within Shotgun. Sometimes we refer to these Tank Apps as *Tank Actions*. They typically appear as items on menus inside of shotgun.

# Using Tank Actions

Tank Actions are visible on the shotgun Home page:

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

A hello-world style Shotgun App would look something like this:


```python
from tank.platform import Application

class LaunchPublish(Application):
    
    def init_app(self):
        """
        Register menu items with Shotgun
        """
        
        p = {
            "title": "Hello, World!",
            "entity_types": ["Version"],
            "deny_permissions": ["Artist"],
            "deny_platforms": ["Windows", "Mac", "Linux"],
            "supports_multiple_selection": False
        }
        
        self.engine.register_command("hello_world_cmd", self.do_stuff, p)
        

    def do_stuff(self, entity_type, entity_ids):
        # this message will be displayed to the user
        self.engine.log_info("Hello, World!")
        
```

We use the `register_command` method to add stuff to Shotgun's menus. You will need to supply the following parameters via the param dictionary:

* **title** - The string to appear in the Shotgun action menu.
* **entity_types** - a list of Shotgun entity types for which this item should be visible.
* **deny_permissions** - a list of Shotgun permission roles for which this item should be *excluded*.
* **deny_platforms** - a list of platforms (`Windows`, `Mac` or `Linux`) where this item should be *excluded*.
* **supports_multiple_selection** - whether this item supports multiple selected items in shotgun or not. 

The first parameter to the `register_command` method is a string which uniquely identifies this command. You may for example want to have multiple commands titled "Create Folders", but for different Shotgun entity types. Each of these will need their own call to register_command, like this:

```python

# artists cannot 
p = {
    "title": "Create Folders",
    "entity_types": ["Shot"],
    "deny_permissions": ["Artist"],
    "supports_multiple_selection": True
}
self.engine.register_command("hello_world_cmd", self.do_stuff, p)

p = {
    "title": "Create Folders",
    "entity_types": ["Shot"],
    "deny_permissions": ["Artist"],
    "supports_multiple_selection": True
}
self.engine.register_command("hello_world_cmd", self.do_stuff, p)



```


The second parameter to the `register_command` method is a callback to the method that will do the actual work. This callback will be passed the two parameters `entity_type` and `entity_ids`, so your callback will always need to have the form

```python
def callback(entity_type, entity_ids):
   # do stuff
```



