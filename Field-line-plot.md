Again, BRender built-in function can take completely arbitrary raw data of field line trajectories. Here, however, we will also discuss how to generate such trajectories for TRISTAN output data.

> Example `.py` file with all the code can be found [here](https://github.com/haykh/brender_astro/tree/master/examples/field_lines_plot).

### Making trajectories
The parameters that go into `brender.generateFieldlines()` function are somewhat more complicated, but the default values will presumably work for most of the cases.
```python
density = 1. # <-- provides the density of field lines
n_traj = 50 # <-- number of total field lines to be plotted (usually ~50 is enough)
max_dist_from_center = 120 # <-- in some cases you want to cut out those trajectories that are far from the center
seg_step = 0.2 # <-- this is the integration step
min_fldline_length = 100 # <-- to get rid of field lines that are too short
```
We then specify the filename, where the 3D vector grid data is stored and the key-values, e.g., ('bx', 'by', 'bz') or ('jx', 'jy', 'jz'):
```python
keys = ('bx', 'by', 'bz')
fname = '/path/to/flds.tot.001'
trajectories = brender.generateFieldlines(fname, density, keys, n_traj, max_dist_from_center, min_fldline_length, seg_step)
# all the variables other than `fname` are optional
# default values are:
# density = 1., keys = ('bx', 'by', 'bz'), n_traj = 100, max_dist = 120, min_seglen = 100., seg_step = 0.2
```

### Visualizing field lines
`trajectories` generated above is an array of lines (arrays) containing (x, y, z) coordinates of each point. All the coordinates, of course, are normalized accordingly to fit the 2x2 cube and correspond to the volumetric plot.

We then do:
```python
name = 'b-field' # <-- name can be specified
intens = 1.
col = (1, 1, 1)
curve_obj = brender.createFieldlines(name, trajectories, intens = intens, col = col)
# `intens` and `col` are optional arguments
# if they're not specified, default values will be applied
```
This generates an object (curve collection) that mimics the field-lines estimated from the 3D grid data above. The brightness and color of field lines can be adjusted in the Materials tab later (adjust the `Emit` value in the `Shading` menu).

![emit](https://i.imgur.com/5p1jyAi.png)
