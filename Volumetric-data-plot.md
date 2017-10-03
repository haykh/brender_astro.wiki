Before starting this section make sure to have a camera set up. Also if there's a bounding box in the scene, it's generally easier to navigate and understand the directions in space. So before moving forward, check [previous tutorial](https://github.com/haykh/brender_astro/wiki/Basics-of-BRender) on basics of BRender.

> Example `.py` file with all the code can be found [here](https://github.com/haykh/brender_astro/tree/master/examples/volumetric_plot).


### Generating VOXEL data
In general BRender is not constrained to any specific code output, and can be fed by any sort of Blender VOXEL (volumetric pixel) data file generated in advance. So if you know how to generate a `.bvox` file from a specific code output, feel free to skip to the next section where we'll be making a volumetric plot.

Here we'll discuss how to generate a `.bvox` file for TRISTAN output (`hdf5`), which will be later used to make a plot. We first need to specify several paths and names (all this is done in the Blender console):

```python
# For tigressdata do this whole procedure from outside Blender python console
out_path = '/output/dir/for/bvox/' # <-- make sure to have slash in the end
fname = '/code/output/dir/flds.tot.001' # <-- this one is specifically a TRISTAN output file
prefix = 'dens' # <-- this is the prefix name of the file, in our case - density
```

Let's say we want to plot a density. For that we specify a value function which takes the code data as an input and outputs the desired field in the right form:

```python
def valueFunc(data):
    return data['dens'].value # <-- we output whatever is under 'dens' key value
```

---
> You could think of something more complicated, like a current density normalized by the distance to the center of the grid squared (this is relevant to pulsar magnetosphere simulations).
```python
def valueFunc(data):
    sx, sy, sz = data['jx'].value.shape
    halfx, halfy, halfz = map(np.floor, np.array([sx, sy, sz]*0.5))
    rsquared = np.array([[[((x - halfx)**2 + (y - halfy)**2 + (z - halfz)**2) for x in range(sx)] for y in range(sy)] for z in range(sz)])
    return np.sqrt(np.array(data['jx'].value)**2 + np.array(data['jy'].value)**2 + np.array(data['jz'].value)**2) * rsquared
```
---
We also specify a normalization function:
```python
def normalizeFunc(value):
    return np.log(1. + value) # <-- accepts real value and outputs normalized value
```
Another option to specify is the maximum value. After the normalization, any value in the 3D grid above that maximum value will be diminished and set to that value.

```python
max_val = 0.1 # <-- our function does the following val[val > max_val] = max_val
```
Ok, now we are ready to output a `.bvox` file in the directory specified above.
```python
import to_bvox # <-- this won't work for tigressdata if you're doing it inside Blender python console
bvoxfile = to_bvox.makeBvox(out_path, fname, valueFunc, normalizeFunc, max_val, prefix)
# now bvoxfile is a string containing the path to the generated .bvox file
```

### Making volumetric plot
Now that we have a `.bvox` file and a path to it stored in the `bvoxfile` variable, we need to specify a colormap and an intensity. Both of those parameters can be adjusted later, so don't take them too seriously (we can actually even skip, as they're optional variables):
```python
cmap = [[0.0, # <-- this is the position of the first color tag
            (0, 0, 1, 0)], # <-- this is the color in terms of (r, g, b, a)
        [0.2,
            (0, 0, 1, 0.5)],
        [1,
            (1, 0, 0, 1.)]]
intens = 10.
shape = (2, 2, 2) # <-- any desired shape
```
We now can make a volumetric plot:
```python
volume_cube = brender.createVolumePlot(bvoxfile, cmap, name, intens, shape = shape)
```
This creates a cube and fills it in according to voxel data. Below is a rendering result of such a plot.

![volrender](https://i.imgur.com/Ib4GKVh.png)

> If you don't know the shape in advance, you can use the following code:
```python
# fname = full path to hdf5 file
# key = any of the keys that has the right shape
shape = np.array(to_bvox.getShape(fname, key))
shape = shape / (2.* shape.min()) # normalization
```
---
Again, feel free to play around with all the parameters including the colormap and the intensity in the Textures tab as shown below (or [here](https://giphy.com/gifs/3ov9jNmobxXefLjFEQ/fullscreen)).

> We can also enable the interactive viewport to look at the result from different angles on the fly (see [this link](https://github.com/haykh/brender_astro/wiki/Basics-of-BRender#interactive-viewport) on how to do this).

![cmap](https://media.giphy.com/media/3o7aCQjCZHhuoi0mv6/giphy.gif)
