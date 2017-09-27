1. If you haven't cloned this repo yet, it's time to do it.

    ```sh
    $ cd /any/folder/you/like/
    $ git clone https://github.com/haykh/brender_astro.git
    ```
2. Then navigate to `initialize_blender/` inside the cloned repository and open `init_script.py`.
3. Modify the path in the 2-nd line writing the correct path to the downloaded repo. Also set the render directory, where all your renders will be changed (line 35). This can be modified later on the fly.
4. Open `bash_profile` with `$ open -e ~/.bash_profile` and add the following line with a correct path to the downloaded repo:

    ```sh
    alias blender='/Applications/blender.app/Contents/MacOS/blender -P /path/to/brender/intialize_blender/init_script.py'
    ```
5. Restart the terminal. Now every time you do `$ blender` in the terminal, the Blender app will launch pre-running the `init_script.py`, which imports the module and does a quick setup of lighting, render and camera.

6. Copy `initialize_blender/startup.blend` file to `/Users/%user%/Library/Application Support/Blender/2.**/config`. This will set a default working screen that (for me) fits the best for coding + visualization.

Now run `$ blender` from the terminal. You should see two Blender windows like [this](https://i.imgur.com/9EYTzDD.png).

![macos_blender_windows](https://i.imgur.com/9EYTzDD.png)

From left to right:
- code editor in case you want to run or edit a large script;
- python console that uses Blender's bundled Python 3 (most of the time we'll be using this console);
- 3D viewport with all the objects of our scene;
- rendered image, which is now just empty.

In 3D viewport you should already see a camera and an "Empty" object created. The latter is basically a point where the camera is directed. 