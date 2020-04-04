First of all, I express my gratitude to [matteosecli](https://github.com/matteosecli), for helping in writing this instruction =)

For use video2midi on Mac OS you need installed Python depencies for video2midi. You can use Homebrew.

- **Step 1**
  Install [Homebrew](https://brew.sh):
  ```bash
  /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
  ```
  ![step 1](https://github.com/svsdval/video2midi/blob/master/docs/macos_install/macos_step_001.png?raw=true)
- **Step 2**
  Install Python 3 via Homebrew:
  ```bash
  brew install python
  ```
  ![step 2](https://github.com/svsdval/video2midi/blob/master/docs/macos_install/macos_step_002.png?raw=true)
- **Step 3**
  Install video2midi's dependencies via Homebrew's Python:
  ```bash
  pip install opencv-python pygame midiutil pyopengl
  ```
  ![step 3](https://github.com/svsdval/video2midi/blob/master/docs/macos_install/macos_step_003.png?raw=true)
- **Step 4**
  Clone [video2midi](https://github.com/svsdval/video2midi)'s git repository:
  ```bash
  git clone https://github.com/svsdval/video2midi.git
  ```
  ![step 4](https://github.com/svsdval/video2midi/blob/master/docs/macos_install/macos_step_004.png?raw=true)
- **Step 5**
  Move into video2midi's folder:
  ```bash
  cd video2midi/
  ```
  ![step 5](https://github.com/svsdval/video2midi/blob/master/docs/macos_install/macos_step_005.png?raw=true)
- **Step 6**
  Put your video (say it's called `yourvideo_720p.mp4`, the suggested resolution is 720p) in video2midi's directory and run video2midi as: 
  ```bash
  python v2m.py your video_720p.mp4
  ```
  ![step 6](https://github.com/svsdval/video2midi/blob/master/docs/macos_install/macos_step_006.png?raw=true)
- **Step 7**
  Fine-tune by following the usage instructions and enjoy!
  ![step 7](https://github.com/svsdval/video2midi/blob/master/docs/macos_install/macos_step_007.png?raw=true)
