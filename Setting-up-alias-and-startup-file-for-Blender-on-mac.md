1. If you haven't cloned this repo yet, it's time to do it.
    ```sh
    $ cd /any/folder/you/like/
    $ git clone https://github.com/haykh/brender_astro.git
    ```
2. Then navigate to `initialize_blender/` inside the cloned repository and open `init_script.py`.
3. Modify the path in the 2-nd line writing the correct path to the downloaded repo.
4. Open `bash_profile` with `$ open -e ~/.bash_profile` and add the following line with a correct path to the downloaded repo:
    ```sh
    alias blender='/Applications/blender.app/Contents/MacOS/blender -P /path/to/brender/initialize_blender/init_script.py'
    ```
5. Restart the terminal. Now every time we do `$ blender` in the terminal, the Blender app will launch pre-running the `init_script.py`, which imports the module and does a quick setup of lighting.

6. Copy `initialize_blender/mac/startup.blend` file to `/Users/<user>/Library/Application Support/Blender/2.**/config`. This will set a default working screen that (for me) fits the best for script-based visualization.

Now once you run:
```sh
$ blender
```
from the terminal, you should see two Blender windows (especially convenient if you use two screens).

![window1](https://i.imgur.com/p5xJ0xE.png)
- (_left_) code editor in case we want to run or edit a large script
- (_right_) python console that uses Blender's bundled Python 3 (most of the time we'll be using this console)
- (_down_) code editor log

![window2](https://i.imgur.com/DlvGyUN.png)
- (_left_) 3D viewport with all the objects of our scene
- (_middle_) rendered image will be displayed here, which is now just empty
- (_right_) `Properties` tab with all the material and object properties

7. You can also configure your own workspace layout (consoles, 3d viewports etc) and save it as default by doing `Ctrl+U`.
