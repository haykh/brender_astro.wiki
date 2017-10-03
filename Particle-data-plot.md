In this tutorial we will learn how to do a 3D scatter plot of particles, given their (x, y, z) coordinates and species. Again, all the functions can be used in general for any raw data.

> Example `.py` file with all the code can be found [here](https://github.com/haykh/brender_astro/tree/master/examples/particle_plot).

### Generating raw particle data (for TRISTAN)
For simplicity we will first save the particle data to the `.dat` file before importing it. Again, the normalization will be done, so that all the coordinates lie in the 2x2 cube.
```python
 # For tigressdata do this whole procedure from outside Blender python console
out_path = '/output/directory/' # <-- make sure to have slash in the end
fname = '/path/to/data/file/prtl.tot.001' # <-- this filename is specific to TRISTAN hdf5 file
n_particles = 20000 # <-- number of particles per each sort (electron, positrons)
shape = (1000, 1000, 1000) # <-- the original shape of the simulation box

import particle_output
# file path to .dat file with particle data is stored in `fpath`
fpath = particle_output.makeParticles(out_path, fname, shape, n_particles)
```
The data is saved in the following format `x-coord y-coord z-coord index`, indented with spaces
```
...
0.489189982414       0.322778105736     -0.145170211792     0.0
0.141186237335       0.023298740387      0.217335581779     1.0
0.0359609127045      0.555293083191      0.461869955063     1.0
0.239744901657      -0.102848827839     -0.0335821509361    0.0
0.559054493904      -0.232338726521     -0.203812539577     0.0
0.00566852092743    -0.0149719715118    -0.410576581955     0.0
-0.157142400742     -0.270743906498     -0.156382620335     1.0
...
```
Index is used for simplicity, usually to distinguish species, and can have any possible value.

### Making particle plot
To visualize particles we'll be using halo objects with a given specific size (you can play later with that parameter). To create particle mesh, we simply need an array of coordinates lying in the 2x2 cube. For this, we'll need to import the previously saved particle data:
```python
import numpy as np
xs, ys, zs, inds = np.loadtxt(fpath, unpack=True, usecols=(0,1,2,3)) # <-- this imports all the data

# this takes only the coordinates that have ind = 0 on them
xs_e = xs[inds == 0]
ys_e = ys[inds == 0]
zs_e = zs[inds == 0]
coords_e = list(zip(xs_e, ys_e, zs_e))
# this takes only the coordinates that have ind = 1 on them
xs_i = xs[inds == 1]
ys_i = ys[inds == 1]
zs_i = zs[inds == 1]
coords_i = list(zip(xs_i, ys_i, zs_i))
```
So now we have two simple lists with (x, y, z) coordinates which we pass to our BRender function. Note, that we need to specify the halo sizes, colors (e.g. for different species) and names for each mesh:
```python
red = [1, 0, 0] # <-- RGB
blue = [0, 0, 1] # <-- RGB
halo_size = 0.005
part_lec = brender.createParticleMesh(coords_e, red, halo_size, 'lecs')
part_ion = brender.createParticleMesh(coords_i, blue, halo_size, 'ions')
```
The result will look like this.

![particledata](https://i.imgur.com/ORCTtMT.png)

We now have two particle meshes created of two different colors. Again you can select them and play around with the parameters in the Materials tab. Also don't forget to check out the [interactive regime](https://github.com/haykh/brender_astro/wiki/Basics-of-BRender#interactive-viewport) with particle data plotted.

![mattab](https://i.imgur.com/uGwtwky.png)
