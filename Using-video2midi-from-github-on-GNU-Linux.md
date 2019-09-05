For use video2midi on GNU/Linux you need installed Python depencies for video2midi. You can install  with two ways:

First way:
- Open your package manager
- Find and install python and python-pip (if not installed)
- Then open the "terminal emulator" and type: 
```bash
pip install opencv-python midiutil pygame pyopengl
```

Second way:
- For debian based GNU/Linux distribution open the "terminal emulator" and type:
```bash
sudo apt install python-opencv python-pygame python-midiutil python-opengl
```
- then enter your sudo password.

Then after sucsessfuly installing python and depencies, you need to change the working directory to the directory where locate the v2m.py script and run v2m with your favorite video file, and type: python ./v2m.py "favorite video file"

```bash
python ./v2m.py "my favorite video file.webm"
```