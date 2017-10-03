### Clone BRender repo
1. Go to any desired directory of your choice.
2. Do `$ git clone https://github.com/haykh/brender_astro.git` to clone the repo.
3. The library and all the necessary files will be downloaded to the current directory.

We'll next download the Blender app. This requires several hundreds MB of disk space, so be prepared.

### Installing and configuring Blender
1. Download Blender 2.76 from [here](http://download.blender.org/release/Blender2.76/blender-2.76-linux-glibc211-x86_64.tar.bz2).
2. Extract the archive.
> We then need to adjust some of the Blender import/export files. You can do it manually following steps 3-6, or you can simply download the already fixed files and replace the original ones (see step 7).

3. Navigate to the following folder:
	```sh
	$ cd /path/to/blender/2.76/scripts/addons/io_scene_obj/
	```
4. Open `import_obj.py` and add these two lines:
	```python
	# ...
	elif line_id == b'tf':
	    # rgb, filter color, blender has no support for this.
	    pass
    elif line_id == b'em': # ADD THIS LINE (BRender)
	    context_material.emit = float_func(line_split[1]) # ADD THIS LINE (BRender)
	elif line_id == b'illum':
	    illum = int(line_split[1])
    # ...
	```
5. In the same file comment out the following line:
	```python
	# ...
	if emit_value > 1e-6:
        # We have to adapt it to diffuse color too...
        emit_value /= sum(context_material.diffuse_color) / 3.0
	# context_material.emit = emit_value # <- COMMENT THIS LINE OUT (BRender)
	if not do_ambient:
		context_material.ambient = 0.0
	# ...
	```
6. Save the file and open `export_obj.py`. Add this line and save the file:
	```python
	# ...
		elif mat.use_transparency and mat.transparency_method == 'RAYTRACE':
			fw('illum 9\n')  # 'Glass' transparency and no Ray trace reflection... fuzzy matching, but...
		else:
			fw('illum 2\n')  # light normaly
		fw('em %.6f\n' % mat.emit) # ADD THIS LINE (BRender)
	else:
	    # Write a dummy material here?
    # ...
	```

7. Just in case, I added two of those `.py` files [here](https://github.com/haykh/brender_astro/tree/master/blender_files/2.76_tigressdata) for Blender 2.76, so you can just download and replace the original ones which are in here `/path/to/blender/2.76/scripts/addons/io_scene_obj/`.
