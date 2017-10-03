1. If you haven't cloned this repo yet, it's time to do it.
    ```sh
    $ cd /any/folder/you/like/
    $ git clone https://github.com/haykh/brender_astro.git
    ```
2. Then navigate to `initialize_blender/` inside the cloned repository and open `init_script.py`.
3. Modify the path in the 2-nd line writing the correct path to the downloaded repo.
4. Open `bash_profile` with `$ gedit ~/.bashrc` and add the following line with a correct path to the downloaded repo and blender:
    ```sh
    alias blender='vglrun /path/to/blender/blender -P /path/to/brender/initialize_blender/init_script.py'
    ```
> Make sure you have pre-loaded module `virtualgl`. Check this by doing `$ module list`. To load it you can do `$ module load virtualgl/2.3.3`.

5. Restart the terminal. Now every time we do `$ blender` in the terminal, the Blender app will launch pre-running the `init_script.py`, which imports the module and does a quick setup of lighting.

6. Copy `initialize_blender/tigressdata/startup.blend` file to `/home/<username>/.config/blender/2.76/config/`. This will set a default working screen that (for me) fits the best for script-based visualization.

Now once you run:
```sh
$ blender
```
from the terminal, you should see the following Blender window.

![window0](https://i.imgur.com/jxY71lc.png)
- (_top left_) 3D viewport with all the objects of our scene
- (_top right_) rendered image will be displayed here, which is now just empty
- (_right_) `Properties` tab with all the material and object properties
- (_bottom_) python console that uses Blender's bundled Python 3 (most of the time we'll be using this console)

Feel free to readjust sizes and positions of each screen.

7. You can also configure your own workspace layout (consoles, 3d viewports etc) and save it as default by doing `Ctrl+U`.
