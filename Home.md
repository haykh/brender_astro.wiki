# BRender
## Python-based data visualization module for Blender

### _Updated library to be posted soon_

### Step-by-step guide

- Installing and configuring Blender
    - [on MacOS][inst1]
    - [on tigressdata machine][inst2]
- Setting up alias and startup file for Blender
    - [on MacOS][conf1]
    - [on tigressdata machine][conf2]

> For _tigressdata_ users: unfortunately for tigressdata system we are unable to install `h5py` library for the Blender-bundled python 3. Thus, you'll not be able to read `hdf5` files and generate output from __inside__ of Blender console. Instead, read and generate files from the outer python (e.g., do `$ module load anaconda3` to load anaconda) using `particle_output` and `to_bvox` modules included in the BRender repo.

### Working with BRender

- [Basics of BRender][basic]
- [Plotting 3D volumetric data][voxel]
- [Visualizing particles][prtl]
- [Plotting the field lines][fldln]
- [Examples][examp]

[inst1]: https://github.com/haykh/brender_astro/wiki/Installing-and-configuring-Blender-on-mac
[inst2]: https://github.com/haykh/brender_astro/wiki/Installing-and-configuring-Blender-on-tigressdata
[conf1]: https://github.com/haykh/brender_astro/wiki/Setting-up-alias-and-startup-file-for-Blender-on-mac
[conf2]: https://github.com/haykh/brender_astro/wiki/Setting-up-alias-and-startup-file-for-Blender-on-tigressdata
[basic]: https://github.com/haykh/brender_astro/wiki/Basics-of-BRender
[voxel]: https://github.com/haykh/brender_astro/wiki/Volumetric-data-plot
[prtl]: https://github.com/haykh/brender_astro/wiki/Particle-data-plot
[fldln]: https://github.com/haykh/brender_astro/wiki/Field-line-plot
[examp]: https://github.com/haykh/brender_astro/tree/master/examples

> Some of the features are copied from [AstroBlend](http://www.astroblend.com/).
