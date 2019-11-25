Welcome to the SDbackup wiki!

The SDbackup tool is intended to create and maintain a backup image of an SD card that is used as boot disk. For example for the SDcard of a Raspberry Pi. The tool creates an image and with the -s flag it can update and synchronize the image from the local running image. 
The image file can be used to re-create the SD card in the state of the last sychronization. On Linux use the dd command to write the image to a SD card. On windows use the Win32diskImager tool.
For obvious reasons the SD card image file cannot reside on the SD card itself. Use a NFS share or a second SD card to storge the image file. 

The **-c** option creates a new image file and partitions it according to the SD card we are backing up. The -c option is intended to be used manually to do the first copy of the SD card.

If the image file exists and contains the needed partitions and file systems, then the **-s** option can be used to synchronize the image file with the SD card the OS is running from.

The **-r** option resizes the root file system of the SD card such, that only 10% of free space are available in the image file. In synchronize mode (-s) the **-r** option can extend the root file system or shrink it according to the changed space used on the local SD card.

The **-v**, **-q** and **-d** options control the output of the tool. With **-q** the tool is quite and under normal execution does not output anything. Only error messages will be shown. This is intended for offline execution for example using cron. The **-v** option is verbose mode. All steps of the process are shown. The **-d** option is debug mode, where all executed commands and their output is displayed. Error messages are always displayed regardless of the mode.

The option **-M** with the modifier **-n** is intended for debug and maintance of the image file. The file systems contained in the image file are mounted and kept after run. The file systems and loop devices need to be unmounted manually and destroyed.

Option **-m** can be used to mount a file system, where the image is stored on. That can be a second SD card or any other file system defined in /etc/fstab.

