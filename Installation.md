# Supported Operating Systems

IDF should work on Mac OS X and most flavors of Linux. It does not support Windows.

# Prerequisites

IDF requires a couple of libraries that you'll need to install via your package manager if they're not already present.

**Linux (RedHat variants)**  
`sudo yum install libudev libudev-devel`

**Linux (Debian variants)**  
`sudo apt-get install udev libudev-dev`

**Mac OS X**  
The IOKit and CoreFoundation frameworks are required and should already be present. You'll have to find a Mac guru (not me) if they're not.

### Java

You'll also need at least Java SE 8 if you want to use the [[Virtual Hand Controller]].

# Compiling

**Trick**  
If you're using IDF with [Trick](https://github.com/nasa/trick), you don't need to build the IDF library. Stop reading this page and skip to [[Trick Integration]]!

**Standalone**  
I don't have any fancy configure script yet, so just `cd` to the top directory, type `make`, and cross your fingers! `libidf.a` will appear in the `build/lib` directory (hopefully).

# Installing
There's no install target yet either. One day, I'll learn Autotools. But not today.