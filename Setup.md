# Installation

## Installing the binary

What you need to download:

| |Windows |Linux |Mac
| --- | --- | --- | ---
|roll |bin/roll.exe |bin/roll |nothing
|libroll |bin/libroll.dll |bin/libroll.so |nothing

## Installing from source
First of all: Clone the source code using Git/ Download from Github.
### Windows
Depending on your compiler, your antivirus' heuristics analysis might give a false positive. In that case, disable it during this process. 
#### Using [MinGW]( http://mingw.org/ )
1. Install MinGW (duh!)
2. Navigate to the "roll/libroll" folder within MinGW
3. Run the first 3 commands within "mingw-build.txt" through MinGW
4. Go back to the "roll" folder
5. Run the last "mingw-build.txt" command through MinGW

#### Other environments
Usually you can just add all of libroll's source files into one and roll.cpp into another project within your IDE.
Just make sure you link roll using the flag "-lroll".

### Linux
1. Navigate to the "roll/libroll" folder using your terminal of choice.
2. Run "build-linux.sh" from it.

### Mac
nothing.