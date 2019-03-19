# Applying a Color Scheme to any Windows Terminal (Including WSL)

## Download the ColorTool

In the official Windows [repo](https://github.com/Microsoft/console) for the console/terminal, navigate to ``tools/ColorTool`` and download the latest release. Extract the tool to any place (on the windows file system).

## Running the ColorTool
Usage:
````bash
# in bash
# let PATH_TO_COLORTOOL be the path to the download location on the drive
cd /mnt/c/PATH_TO_COLORTOOL

# running without options shows usage
./ColorTool.exe

# sets scheme campbell as both default and current for current console (x option is required for WSL)
./ColorTool.exe -x -b campbell
````

## Additional Color Themes

Additional themes can be found e.g. [here](https://github.com/mbadolato/iTerm2-Color-Schemes). All ``.itermcolors`` compatible schemes can be used.

Download files and put them into the ``/schemes`` directory.
