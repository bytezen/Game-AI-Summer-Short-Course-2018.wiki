## Tools 
This course requires the following tools to be installed:
* [Python 3](https://www.python.org/downloads/)
* [Pygame 1.9+](https://www.pygame.org/wiki/GettingStarted#Pygame%20Installation)
* [Pgzero](http://pygame-zero.readthedocs.io/en/stable/installation.html)
* Optional: [Github Desktop client](https://desktop.github.com/) (if you would like to be able to easily checkout the code examples)

There are installation guides for Windows, Mac, and Linux operating systems for each of these packages on line.  I have found that the installations can be a bit tricky, so following are some Windows and OSX specific tips. I have not installed on Linux so you will have to follow the appropriate installation guides from the sites above to install on Linux variants.

Following are installation and setup tips for different platforms based on my experiences.

----
## Windows Installation
#### 1. Install Python 3.7 
* [Python Official Site](http://python.org/download)
* Download the 32 bit version
* Follow these instructions when prompted by the [installer](http://www.pitt.edu/~naraehan/python3/getting_started_win_install.html)

#### 2. Install Pygame
* Go to this [site](https://www.lfd.uci.edu/~gohlke/pythonlibs/#pygame)
* In the Section titled _Pygame_ download this file:
```pygame‑1.9.4.dev0‑cp37‑cp37m‑win32.whl```
* Once you have downloaded it then open a Command Prompt window in windows
* Navigate to the folder where you downloaded the file above.  
  ```C:> cd and path to the folder```
* Check that you are in the correct folder by entering: ```dir``` at the command prompt
  * you should see the ```.whl``` file that you downloaded in this step
* At the prompt enter the following command
```pip install <the exact name of the file>```
#### 3. Install pgzero.
* You should now be able to install Pygame Zero by typing: ```pip install pgzero```


----
## Mac OS Installation
#### 1. Install Python
Depending on your setup this may take several steps. The good news is that it is easy, in my experience. Simply follow the steps on this [blog post](https://docs.python-guide.org/starting/install3/osx/)

#### 2. Install pgzero
Now that you have installed python3 it should be very easy to install pgzero
* Open a terminal window

