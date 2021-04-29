# After installing the video2midi.
## Step 0. Run the Video2Midi:
* 0.1. in command line change work directory to directory where locate v2m.py
* 0.2 type python v2m.py and your video file path, for example: python v2m.py "D:\videos\themusic.mp4" or python v2m.py "this is best music.mkv"
* 0.3. When video2midi load the video, you will see the video2midi main window:

![mainwindow](https://github.com/svsdval/video2midi/wiki/imgs/window/main.png)

Follow few steps to make your first midi:

## Step 1. You need to setup the keys, they looks like:

![keyboardkeyslookslike](https://github.com/svsdval/video2midi/wiki/imgs/keys/keyboard_keys.png)

For this you need use mouse and keyboard....

* 1.1. Press right mouse button, and set position of the first white key.
* 1.2. Scroll mouse wheel or press on keyboard Left and Right arrows to increase or decrease horizontal spaces between the keys.
* 1.3. Press on keyboard Up and Down arrows keys to increase or decrease vertical spaces between the keys.
* 1.4. For scroll the Video by 100 frames press PageUp and PageDown, for scroll by 1 frame press Shift key + PageUp/PageDown

After this manipulations you will see something like this:

![keyboardlookslike](https://github.com/svsdval/video2midi/wiki/imgs/keys/keyboard.png)

The some keys on the virtual keyboard will change self colors and shape and show you that keys are determinate as pressed.

## Step 2. You need to set up the used colors on color map window:

![color_map](https://github.com/svsdval/video2midi/wiki/imgs/window/color_map.png)

* 2.1. Each row (is a paired colors for a single channel), for example: light green and dark green connected to the channel 1, light-blue and dark-blue connected to the channel 2 and etc...
* 2.2. Based on the above choose and update the colors, light colors to white keys, dark to black keys. 
* 2.3. For this you need to move the mouse to "color map" window.
* 2.4. Press left mouse button on selected color.
* 2.5. Then move mouse to color on video which you want to pick the color.
* 2.6. Then on your keyboard press CTRL key and left mouse button that will update selected color on "color map" window
* 2.7. Then change key sensitivity on "Settings window" this will change permissible variation for determine as pressed key which depends on difference between colors on "color map" and colors which reads from the video.

## Step 3. Set up the main settings on "Settings" window.
![settings](https://github.com/svsdval/video2midi/wiki/imgs/window/settings.png)
* 3.1. Choose the base octave for midi reconstruction. Default octave is 3. For this press on your keyboard [ key or ] key to increase or decrease base octave.
* 3.2. Choose tempo for midi reconstruction. This will generate notes with different duration for 120bpm and 60bpm.

## Step 4. Run reconstrunction
* 4.1. Press on keyboard F2 key to save the your setting on you drive. Settings will be saved as specified video file name + .ini. When you run the video2midi with specified video file name, video2midi will load saved setting, or you can press F3 key to load settings.
* 4.2. Press ok keyboard Q key, to run reconstruction process, space to break the reconstruction ans save reconstructed notes to midi.
* 4.3. After reconstitution process done, you will get output file named as specified video file name + 'output.midi'
* 4.4. Not all DAW split by channels midi type 0/1/2 while import. So if your DAW import multichannel midi as single channel track, try play with output midi format. Default midi output type is 0.