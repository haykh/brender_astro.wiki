Now that we have everything set up and have Blender windows open with console and pre-loaded python script, let's try to do some basics. First in the console do:

```python
import brender
```

This will import BRender module with all the functions.

### Camera

Let's first create a camera and an empty object which will serve as a flag where the camera will be pointing.
```python
# creating Camera() class instance my_cam
my_cam = brender.initilizeCamera()
```
By default it will have a location `(4.5, -2.0, 2.0)`, which can be changed by doing:
```python
my_cam.location = (3.2, -2.5, 1.4)
```
We can also change where the camera is pointing:
```python
my_cam.pointing = (0.4, 1., 1.)
```
This might be handy when doing an animation and need a complex camera motion. Other options to play around with:
```python
my_cam.type = 'PERSP' # 'ORTHO', 'PANO' # <- this is camera type
my_cam.lens = 50 # <- focal length for type 'PERSP' camera type only
my_cam.ortho_scale = 3.5 # <- orthographic scale for type 'ORTHO' camera type only
```

If you want to explore the attributes further, feel free to navigate cursor on different parameters in the Properties bar. When hovering over, Blender will show the python script for the attribute, such as `bpy.data.cameras['Camera'].type`, where `bpy.data.cameras['Camera']` is our `my_cam` object.

![cam](https://media.giphy.com/media/xT9IgKNMXqJA97aZPO/giphy.gif)

### Rendering

Let us first assign a render directory and a desired tag-name for the rendered images.

```python
render_directory = '/directory/of/choice/'
name = 'my_rend'
render = brender.Render(render_directory, render_name)
```

Now if we want to render an image from the active camera we simply run:
```python
render.render()
```

This is handy if we're doing multiple shots, but if we just want to look at a single snapshot, it's probably easier to press `F12` (`fn+F12` for Mac) for quick render. The result will be shown in one of the Blender windows.

We can also change the resolution of our render by doing
```python
brender.Render.set_resolution(1000, 1000) # <- these are the values I usually use
```

> [Here](https://github.com/haykh/brender_astro/tree/master/examples/making_movie) is the example of how one can make a movie with `render.render()` and `brender.Camera`.

### Bounding box

In some cases we'll need a simple bounding box to make a 3D image more clear for perception. In BRender we can simply do:

```python
col = (0., 0.7, 0.8) # <-- color in RGB format
intens = 0.5 # <-- emission intensity
b_box = brender.createBoundingBox('A', col=col, intens=intens)
# `col` and `intens` are optional arguments
# if they're not specified, default values will be applied
# they can be adjusted later from the Materials tab
```

![Bounding box](https://i.imgur.com/qwJ7SaH.png)

This will create a 2x2 bounding box centered in the `(0,0,0)`. Again, we can adjust it's position, size by doing:
```python
b_box.location = (3, 1, 4)
b_box.dimensions = (2, 1, 7)
```

> __Important note__: I naturally prefer to keep everything simple, so all the visualization made in this module will be rescaled and plotted in the 2x2 cube centered in the (0,0,0).

We can also change the material parameters, such as the emission intensity for the bounding box (or anything else). The easiest way to do this is to access the material tab in the Properties and adjust the relevant numbers (see the animation below or [here](https://giphy.com/gifs/3ohhwFIRqW0JrctLTW/fullscreen)).

![bbox color](https://lh3.googleusercontent.com/agsSGOy74QGDdZl9VENWSBHslLJC6O--aiqwk-Yy_TFjFA9bzO56HnYiJLQWOHTTeleXnvlHyMLB-tQ=w1920-h935)

### Creating a neutron star

Sometimes it's useful to visualize a simple object (such as a star) along with the simulation results to give a sense about the scales involved. In BRender you can do this by simply typing:
```python
name = 'neutron_star'
size = 0.05 # <-- this specifies the size
ns_obj = brender.createNetronStar(name, size) # <-- loc = (X,Y,Z) and color = (R,G,B) are optional parameters here
```
You can later adjust all the parameters from the Properties tab, or you can also do this with a script:
```python
ns_obj.scale = (0.07, 0.07, 0.07)
ns_obj.location = (1., 0.0, 0.0)
ns_obj.color = (0.4, 0.1, 0.6)
```

### Deleting the object

To ensure that all the related materials and textures are deleted from the scene, it is highly recommended to use the predefined BRender function `brender.delete_object()` to remove the objects. This function takes as an argument the full name of the object. To delete, say, the bounding box, we'd use something like:
```python
brender.delete_object('bbox_A')
```

### Interactive viewport
Sometimes when we need to briefly look at the render result from different angles to choose the right perspective, we can do this without actually rendering the image itself in a sort of interactive render regime.

To do this, activate `Rendered` viewport shading option in the 3D viewport as shown in the animation below (or via the [link](https://giphy.com/gifs/l378md27Q5riS1YQw/fullscreen)). The resulting interactive regime is shown [here](https://giphy.com/gifs/3o7aD5JDwHj6lpnmec/fullscreen).

![rendered](https://media.giphy.com/media/l378md27Q5riS1YQw/giphy.gif)
