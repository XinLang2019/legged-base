## Install
1. Create a new python virtual env with python 3.6, 3.7 or 3.8 (3.8 recommended):
    - `conda create -n clear python=3.8`
    - `conda activate clear`
2. Install pytorch:
    - `pip3 install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu117`
3. Install Isaac Gym
    - Download and install Isaac Gym Preview 3 (Preview 2 will not work!) from https://developer.nvidia.com/isaac-gym
    - `cd isaacgym/python && pip install -e .`
4. Install rsl_rl
    - `git clone https://github.com/leggedrobotics/rsl_rl`
    - `cd rsl_rl && git checkout v1.0.2 && pip install -e .`

5. Install this repo
    - `pip install -e .`


## Train 

 - `python legged_gym/scripts/train.py --task=a1 --headless`

## Play 
 - `python legged_gym/scripts/play.py --task=a1`
