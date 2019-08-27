1. For use video2midi on M$ Windows you need to install Anaconda 2 or Anaconda 3. For this you need to go to official Anaconda web site and click download:
![Downloading Anaconda](https://github.com/svsdval/video2midi/blob/master/docs/win_install/install_01.jpg?raw=true)
2. Then select OS version for Anaconda:
![Downloading Anaconda](https://github.com/svsdval/video2midi/blob/master/docs/win_install/install_02.jpg?raw=true)
3. Then you need to select your preferred version of Anaconda:
![Downloading Anaconda](https://github.com/svsdval/video2midi/blob/master/docs/win_install/install_03.jpg?raw=true)
4. After download is complete you need open the download directory and run installation file:
![Downloading Anaconda](https://github.com/svsdval/video2midi/blob/master/docs/win_install/install_04.jpg?raw=true)
5. You will see something like this:
![Downloading Anaconda](https://github.com/svsdval/video2midi/blob/master/docs/win_install/install_05.jpg?raw=true)
6. Press the "Next >" button:
![Downloading Anaconda](https://github.com/svsdval/video2midi/blob/master/docs/win_install/install_06.jpg?raw=true)
7. Read and accept the license:
![Downloading Anaconda](https://github.com/svsdval/video2midi/blob/master/docs/win_install/install_07.jpg?raw=true)
8. Then select your preferred installation for single user or for all users on your PC:
![Downloading Anaconda](https://github.com/svsdval/video2midi/blob/master/docs/win_install/install_08.jpg?raw=true)
9. Then choose preferred path to installation Anaconda:
![Downloading Anaconda](https://github.com/svsdval/video2midi/blob/master/docs/win_install/install_09.jpg?raw=true)
10. Installation take a while... so you can relax and  go have some coffee ...
![Downloading Anaconda](https://github.com/svsdval/video2midi/blob/master/docs/win_install/install_10.jpg?raw=true)
11. After in the "Start Menu" search and open "Anaconda command prompt":
![Downloading Anaconda](https://github.com/svsdval/video2midi/blob/master/docs/win_install/install_11.jpg?raw=true)
12. Then type or copy&paste "pip install opencv-python midiutil pygame pyopengl" to install all depencies for video2midi
![Downloading Anaconda](https://github.com/svsdval/video2midi/blob/master/docs/win_install/install_12.jpg?raw=true)
13. After a successful installation, you will see something like this:
![Downloading Anaconda](https://github.com/svsdval/video2midi/blob/master/docs/win_install/install_13.jpg?raw=true)
14. Then you need to change the working directory to the directory using the v2m.py script and run v2m with your favorite video file, for example, I use Axel.webm located in the same directoryю
![Downloading Anaconda](https://github.com/svsdval/video2midi/blob/master/docs/win_install/install_14.jpg?raw=true)

I also ask you to make sure that the drivers for the video card are installed, since OpenGL is required for operation. If you not have  hardware accelerated OpenGL  you need to install some software OpenGL render or OpenGL to DirectX wrapper.
