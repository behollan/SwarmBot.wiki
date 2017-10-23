This page contains all the information required to install this project and build from source. Currently it is pretty volatile and untested across most machines. The main build is done using Ubuntu 16.04 inside a virtual machine. 

# Dependencies
Please make sure the following dependencies are installed on your system before you go any further. These can all be a little confusing to install if you've never done it before. Probably worth writing a few example programs before you go past this section so you can verify everything is installed and working properly. 

* [OpenCV](https://opencv.org/) [>3.2]
* [Boost.Org Libraries](http://www.boost.org/) [>1.65.1]
* [ReadLine](http://cnswww.cns.cwru.edu/php/chet/readline/rltop.html#Documentation)
  * On Debian Systems: `sudo apt-get install libreadline6 libreadline6-dev`

# Build instructions
1. Download the current release of the source code [here](https://github.com/behollan/SwarmBot)
2. Unzip to the location you want to install
3. `cd`_`Swarm_Host_Install_Dir`_
4. `cmake .`
5. `make`
6. _It worked_? `Crack a cold one open with the boys`