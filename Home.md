Welcome to the distributional-learn-adult wiki!

## Anaconda

```
cd Downloads
curl -O https://repo.continuum.io/miniconda/Miniconda2-latest-MacOSX-x86_64.sh
```
```
cd ..
bash Downloads/Miniconda2-latest-MacOSX-x86_64.sh
```
Answer 'yes' to all of the questions.

To start using Miniconda, you'll need to close the terminal and reopen it.  Once you have done so, check that Miniconda is installed by typing
```
conda info
```
Miniconda makes itself the default version of python in the terminal.  You can check by typing
```
which python
``` 
Make sure that conda and python are up to date.
```
conda update conda
```
## Required packages
Miniconda doesn't come with many packages, so we can ask conda to install the few packages that we will likely need.
```
conda install pip numpy scipy matplotlib pandas
```

## Install Psychopy
And of course we need to install PsychoPy and it's dependencies.
```
conda install -c erik psychopy=1.80.01dev
```
Answer 'yes' to all questions.  This will take a while - it is downloading all of the packages necessary for psychopy

## Pyglet (if you have OSX 10.10)
If you are using OSX 10.10 or higher, the Pyglet version that Erik's conda recipe pulls has an error in the way that it inspects versions. (It checks 10.10 < 10.6, and assumes you are using an OSX version older than 10.6).  You might need to pull an updated pyglet version.

## Pygame 
Erik's conda install for psychopy gets just about every packages that psychopy requires except Pygame.  Pygame is a really awesome package that has a really great development community.  But getting it installed can be kind of a bear.  The first big problem is that it requires a bunch of dependencies that are hard to get right in conda.  The best way to get these is to use homebrew
```
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
brew install sdl sdl_ttf sdl_image sdl_mixer portmidi
```

The second big problem is that the official repository for Pygame doesn't build properly on OSX.  So we have to retrieve Pygame from a special place (binstar).
```
conda install binstar
conda install -c https://conda.binstar.org/quasiben pygame
```
after you `conda install binstar`, conda might tell you that binstar has a new name.  You might need to try
```
conda install anaconda-client
```
and then install pygame
```
conda install -c https://conda.binstar.org/quasiben pygame
``

