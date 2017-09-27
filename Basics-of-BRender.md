Now that you have everything set up and have Blender windows open with console and pre-loaded python script, let's try to do some basics. First in the console do:

```python
import brender
```

This will import BRender module with all the functions.

### Camera

You should have a camera and an empty object (where the camera is pointing) in the scene.

Let's choose the camera:

```python
my_cam = brender.getCamera()
```

This is a Blender object that has many possible attributes:

```python
# location
my_cam.location = (3.2, -2.5, 1.4)

# 
```
