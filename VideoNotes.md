# VideoNotes

Notizen über Video/Multimedia

## Sonstiges

### Convert .ogv file to .mp4, .webm, .avi in Ubuntu using ffmpeg

To convert a .ogv file to .mp4, .webm or .ovi format you need to install a package called ffmepg. The file can then be converted via the terminal.

To install the ffmepg package, open your terminal and enter the following command. You will be prompted for your password. 

    sudo apt-get install ffmpeg

Once the package has been installed CD to the directory of where your .ogv file is located, and enter the following command below.

Replace {filename} with the filename you wish to convert, and replace new_filename with the new name for the mp4 file. 

    ffmpeg -i {filename}.ogv {new_filename}.mp4

If you wanted to convert your .ogv file to .webm format you would use the following command 

    ffmpeg -i {filename}.ogv {new_filename}.webm

If you wanted to convert your .ogv file to .avi format you would use the following command 

    ffmpeg -i {filename}.ogv {new_filename}.avi

We have only just skimmed the surface of what is achievable using ffmepg. For further information this [link](http://ffmpeg.org/)