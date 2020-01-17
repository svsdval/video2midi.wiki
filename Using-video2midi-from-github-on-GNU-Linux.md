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

Here is a examples:

Step 1, Installing the packages.
```bash
sudo apt install python-opencv python-pygame python-midiutil python-opengl
```
![sudo apt install python-opencv python-pygame python-midiutil python-opengl](https://github.com/svsdval/video2midi/blob/master/docs/gnu_linux_install/var1/1.png?raw=true)
Step 2, Answer "Yes" to continue installation.
![Answer Yes](https://github.com/svsdval/video2midi/blob/master/docs/gnu_linux_install/var1/2.png?raw=true)
Step 3, Download the v2m archive:
```bash
wget https://github.com/svsdval/video2midi/archive/master.zip
```
![Download the v2m archive](https://github.com/svsdval/video2midi/blob/master/docs/gnu_linux_install/var1/3.png?raw=true)
Step 4, Extract the archive 
```bash
unzip master.zip -d v2m
```
![Extract archive](https://github.com/svsdval/video2midi/blob/master/docs/gnu_linux_install/var1/4.png?raw=true)
Step 5, Then you need to change the working directory to the directory where locate the v2m.py script
```bash
cd v2m/video2midi-master/
```
![Change dir](https://github.com/svsdval/video2midi/blob/master/docs/gnu_linux_install/var1/6.png?raw=true)
Step 6, run v2m with your favorite video file, for example, I use The Lord of the Rings - Concerning Hobbits [Synthesia Tutorial]-aHZzk-Ir5jo.mkv located in the same directory:
![9](https://github.com/svsdval/video2midi/blob/master/docs/gnu_linux_install/var1/9.png?raw=true)
Step 7, Enjoy:
![10](https://github.com/svsdval/video2midi/blob/master/docs/gnu_linux_install/var1/10.png?raw=true)

PIP3 instalation example:

Step 1, Install the python3-pip package:
```bash
sudo apt install python3-pip
```
![sudo apt install python3-pip](https://github.com/svsdval/video2midi/blob/master/docs/gnu_linux_install/var2/1.png?raw=true)

Step 2, Then type or copy&paste "pip install opencv-python midiutil pygame pyopengl" to install all depencies for video2midi:
```bash
pip3 install opencv-python midiutil pygame pyopengl
```
![3](https://github.com/svsdval/video2midi/blob/master/docs/gnu_linux_install/var2/3.png?raw=true)
After a successful installation, you will see something like this:
![4](https://github.com/svsdval/video2midi/blob/master/docs/gnu_linux_install/var2/4.png?raw=true)

Step 3, Download the v2m archive:
```bash
wget https://github.com/svsdval/video2midi/archive/master.zip
```
![5](https://github.com/svsdval/video2midi/blob/master/docs/gnu_linux_install/var2/5.png?raw=true)
Step 4, Extract the archive 
```bash
unzip master.zip -d v2m
```
![6](https://github.com/svsdval/video2midi/blob/master/docs/gnu_linux_install/var2/6.png?raw=true)

Step 5, Then you need to change the working directory to the directory where locate the v2m.py script
[Synthesia Tutorial]-aHZzk-Ir5jo.mkv located in the same directory:
```bash
cd v2m/video2midi-master/
```
![7](https://github.com/svsdval/video2midi/blob/master/docs/gnu_linux_install/var2/7.png?raw=true)

Step 6, run v2m with your favorite video file, for example, I use The Lord of the Rings - Concerning Hobbits 
![8](https://github.com/svsdval/video2midi/blob/master/docs/gnu_linux_install/var2/8.png?raw=true)

Step 7, Enjoy ;)
![9](https://github.com/svsdval/video2midi/blob/master/docs/gnu_linux_install/var2/9.png?raw=true)

