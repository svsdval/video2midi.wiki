For install you may go with two different ways: [Watch a video with installing process on YouTube](https://www.youtube.com/watch?v=RvCj-h58QYc), 
Sorry but video no avialible now, because YouTube was remove installation guide with reply: ""We reviewed your content carefully, and have confirmed that it violates our harmful and dangerous policy. We know this is probably disappointing news, but it's our job to make sure that YouTube is a safe place for all.""

[Watch a video with installing process on Rutube](https://rutube.ru/video/1f0ee8350537bf4c89244540334612f4/) / 
[Watch/Download from google drive](https://drive.google.com/file/d/1A_L-i8dqOnoeJHTMgGPEksdCUPk3JEQB/view?usp=sharing)

or use step by step manual with pictures:

Step by step manual:
1. For use video2midi on M$ Windows you need to install Anaconda 2 or Anaconda 3. For this you need to go to official Anaconda web site and click download:
![Downloading Anaconda](https://github.com/svsdval/video2midi/blob/master/docs/win_install/install_01.jpg?raw=true)

2. Then select OS version for Anaconda:
![Downloading Anaconda](https://github.com/svsdval/video2midi/blob/master/docs/win_install/install_02.jpg?raw=true)

3. Then you need to select your preferred version of Anaconda:
![Downloading Anaconda](https://github.com/svsdval/video2midi/blob/master/docs/win_install/install_03.jpg?raw=true)

4. After successful download you need open the download directory and run installation file:
![Downloading Anaconda](https://github.com/svsdval/video2midi/blob/master/docs/win_install/install_04.jpg?raw=true)

5. You will see something like this, so Press the "Next >" button:
![Downloading Anaconda](https://github.com/svsdval/video2midi/blob/master/docs/win_install/install_05.jpg?raw=true)

6. Read and accept the license:
![Downloading Anaconda](https://github.com/svsdval/video2midi/blob/master/docs/win_install/install_06.jpg?raw=true)

7. Then select your preferred installation for single user or for all users on your PC:
![Downloading Anaconda](https://github.com/svsdval/video2midi/blob/master/docs/win_install/install_07.jpg?raw=true)

8. Then choose your preferred path to install the Anaconda:
![Downloading Anaconda](https://github.com/svsdval/video2midi/blob/master/docs/win_install/install_08.jpg?raw=true)

9. Installation take a while... so you can relax and  go have some coffee ...
![Downloading Anaconda](https://github.com/svsdval/video2midi/blob/master/docs/win_install/install_09.jpg?raw=true)

10. After in the "Start Menu" search and open "Anaconda command prompt":
![Downloading Anaconda](https://github.com/svsdval/video2midi/blob/master/docs/win_install/install_11.jpg?raw=true)

11. Then type or copy&paste "pip install opencv-python midiutil pygame pyopengl" to install all depencies for video2midi
![Downloading Anaconda](https://github.com/svsdval/video2midi/blob/master/docs/win_install/install_12.jpg?raw=true)

12. After a successful installation, you will see something like this:
![Downloading Anaconda](https://github.com/svsdval/video2midi/blob/master/docs/win_install/install_13.jpg?raw=true)

13. Then you need to change the working directory to the directory where locate the v2m.py script and run v2m with your favorite video file, for example, I use Axel.webm located in the same directory:
![Downloading Anaconda](https://github.com/svsdval/video2midi/blob/master/docs/win_install/install_14.jpg?raw=true)

I also ask you to make sure that the drivers for the video card are installed, since OpenGL is required for operation. If you not have  hardware accelerated OpenGL  you need to install some software OpenGL render or OpenGL to DirectX wrapper.

For example, when you run v2m you have this error:
```python
Traceback (most recent call last):
  File "C:\ProgramData\Anaconda3_32\lib\site-packages\OpenGL\latebind.py", line 41, in __call__
    return self._finalCall( *args, **named )
TypeError: 'NoneType' object is not callable

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File ".\v2m.py", line 1772, in <module>
    main();
  File ".\v2m.py", line 1530, in main
    loadImage();
  File ".\v2m.py", line 437, in loadImage
    glTexImage2D(GL_TEXTURE_2D, 0, 3, video_width, video_height, 0, GL_RGB, GL_UNSIGNED_BYTE, cv2.cvtColor(image,COLOR_BGR2RGB) );
  File "C:\ProgramData\Anaconda3_32\lib\site-packages\OpenGL\latebind.py", line 45, in __call__
    return self._finalCall( *args, **named )
  File "C:\ProgramData\Anaconda3_32\lib\site-packages\OpenGL\wrapper.py", line 875, in wrapperCall
    raise err
  File "C:\ProgramData\Anaconda3_32\lib\site-packages\OpenGL\wrapper.py", line 868, in wrapperCall
    result = wrappedOperation( *cArguments )
  File "C:\ProgramData\Anaconda3_32\lib\site-packages\OpenGL\error.py", line 232, in glCheckError
    baseOperation = baseOperation,
OpenGL.error.GLError: GLError(
        err = 1281,
        description = b'\xed\xe5\xe4\xee\xef\xf3\xf1\xf2\xe8\xec\xee\xe5 \xe7\xed\xe0\xf7\xe5\xed\xe8\xe5',
        baseOperation = glTexImage2D,
        pyArgs = (
                GL_TEXTURE_2D,
                0,
                3,
                1920,
                1080,
                0,
                GL_RGB,
                GL_UNSIGNED_BYTE,
                array([[[0, 0, 0],
        [0, 0, 0],
        [0, 0, 0],
        ...,
        [0, 0, 0],
        [0, 0, 0],
        [...,
        ),
        cArgs = (
                GL_TEXTURE_2D,
                0,
                3,
                1920,
                1080,
                0,
                GL_RGB,
                GL_UNSIGNED_BYTE,
                array([[[0, 0, 0],
        [0, 0, 0],
        [0, 0, 0],
        ...,
        [0, 0, 0],
        [0, 0, 0],
        [...,
        ),
        cArguments = (
                GL_TEXTURE_2D,
                0,
                3,
                1920,
                1080,
                0,
                GL_RGB,
                GL_UNSIGNED_BYTE,
                array([[[0, 0, 0],
        [0, 0, 0],
        [0, 0, 0],
        ...,
        [0, 0, 0],
        [0, 0, 0],
        [...,
        )
)
```

For solve this problem you can use windows build of MESA 3D is an open source software implementation of OpenGL, Vulkan and etc.
To use Mesa 3D you need:
1. Install the Anaconda 32 bit version
2. Download Mesa3D Windows 32 bit build from here: https://fdossena.com/?p=mesa/index.frag
3. Extract archive to your preferred path of Anaconda 32 bit, for example like this: C:\ProgramData\Anaconda3\opengl32.dll

Replace the system's OpenGL library opengl32.dll in directory  C:/Windows/System32 it bad idea... it will work until you need original hardware accelerated OpenGL ( for example when you change your videocard or sucsessfull installed drivers for your videocard ) ... so be careful ...
