<?xml version="1.0" encoding="ISO-8859-1"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN" "http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd" >
  
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
  <head>
    <meta name="keywords" content="steganography, Steghide, digital images, digital audio, BMP, Bitmap, JPG, Jpeg, AU, WAV, Wave, text editor, encryption" />
    <meta name="description" content="SteGUI homepage" />
    <meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1" />
    <link type="text/css" rel="stylesheet" title="SteGUI style" href="styles/style.css" />
    <title>SteGUI - SteGUI</title>
  </head>

<body>

<h2>SteGUI</h2>

<p class="footer"></p>

<p>
This project aims at developing a graphical front-end for Steghide, that lets 
users perform all the operations we mentioned in the previous pages, adding 
the possibility to display and play the supported image and audio file formats. 
Moreover, a simple text editor was added, which has proven useful to view or 
edit text files to use as payload (Steghide doesn't support text files as 
cover files). This project is still being developed on GNU/Linux systems, with 
Windows support being in the works.
</p>

<h3><a id="lib">Libraries used</a></h3>

<p>
The <a href="http://www.fltk.org">FLTK</a> toolkit was used to build the 
GUI. Written in C++, they allow rapid, platform-independent development 
(FLTK is available on Linux, Windows, Mac OS X) of graphical user interfaces 
with advanced features. It is also possible to make use of 3D graphics with 
OpenGL and GLUT emulation (not used in this project). We shall show some 
screenshots of the front-end in action, that also show the basic FLTK 
look-and-feel, below.
</p>

<p>
The GUI interfaces with Steghide through the 
<a href="http://pstreams.sf.net">PStreams</a> library, written again in C++, 
that permits launching programs from any application and transfer data among 
them the launcher and the launchees in ways similar to shell pipelines. The 
basic concept is indeed very similar to those behind the POSIX.2 functions 
<tt>popen()</tt> and <tt>pclose()</tt>, but PStreams also offers the 
possibility to read both from the <tt>stdout</tt> and <tt>stderr</tt> 
descriptors belonging to the launched processes, and may use bidirectional 
streams rather than traditionally unidirectional pipes. Windows support in 
PStreams is currently in CVS.
</p>

<p>
For audio playing the <a href="http://www.alsa-project.org">ALSA</a> library
was chosen, as it's currently the standard on Linux systems based on 2.6 
kernels. ALSA leaves whatever doesn't belong to the hardware level to user 
space, allowing access to audio system features with an API that is independent 
from the actual driver employed; unfortunately, it is not supported on Windows 
systems.
</p>

<h3><a id="gui">Interfacing with Steghide</a></h3>

<p>
The graphical front-end allows performing all the operations that are 
supported by Steghide in a user-friendly way. From the menu bar you can open 
files in the supported formats, each of which will open a tab inside the main 
window. Every operation may be performed on the currently active open file or 
on any file by selecting its path in the corresponding boxes in dialog windows. 
When a Bitmap or JPEG image file is opened it is immediately displayed, while 
when a Wave or AU audio file is opened a minimal player is shown that allows 
the user to play the file; editing images or audio are advanced features that 
are not part of this project. You can select the currently active open file by 
clicking on any of the open files tabs:
</p>

<div>
<img class="shot" src="http://stegui.sourceforge.net/images/window.png" alt="Main window with some open files" />
<p class="caption">
Main window with some open files
</p>
</div>

<div>
<img class="shot" src="http://stegui.sourceforge.net/images/player.png" alt="Minimal player for playing audio files" />
<p class="caption">
Minimal player for playing audio files
</p>
</div>

<p>
It is always possible to edit text files with the embedded text editor, that 
supports selection, copy and paste operations and lets users save edited files. 
Any file that is opened and not recognized as one of the supported types is 
passed to the text editor and opened as text, as it would happen with any text 
editor. Recognition of file type happens by reading the file header for the 
supported formats, not by checking file extension, nor using any other 
system-dependent heuristics:
</p>

<div>
<img class="shot" src="http://stegui.sourceforge.net/images/openfile.png" alt="Dialog window for file opening with embedded preview" />
<p class="caption">
Dialog window for file opening with embedded preview
</p>
</div>

<p>
The status bar on the bottom of the windows shows information on the open file, 
like size and number of colors if it's an image or sampling frequency if it's a 
an audio file. This information is also read from the file header (in the case 
of JPEG files with the <a href="http://www.ijg.org/">Libjpeg</a> library), 
where possible.
</p>

<h4><a id="embed">Embed</a></h4>

<p>
From the <em>Actions</em> menu you can select the <tt>Embed...</tt> item, that 
will show the window below:
</p>

<div>
<img class="shot" src="http://stegui.sourceforge.net/images/embed.png" alt="Dialog window for the Embed operation" />
<p class="caption">
Dialog window for the Embed operation
</p>
</div>

<p>
You can put the names of files to operate on in this window. By selecting 
the appropriate checkboxes it is possible to set the relevant compression and 
Cryptography options and choose whether to include the name of the embed file 
and the checksum or not. In the same window you can input a passphrase that 
will be requested when trying to extract the payload from the stego file that 
is output; the passphrase can optionally be empty.
</p>

<p>
The checkbox labeled <em>Overwrite output file</em> specifies whether SteGUI 
should overwrite an existing file that has the same name as the chosen stego 
file. If this checkbox is not checked and a file exists that has the same name 
as the stego file, the user is instead shown a dialog window where he or she 
can choose whether to overwrite the file or choose a different output name.
</p>

<p>
The options thus set are interpreted by the graphical interface and passed to 
Steghide. Since the actual operations are performed by Steghide, there is 
obviously no difference between stego files produced from the command line or 
the GUI, thus it's possible to extract payloads from the command line from 
stego files built by this front-end, and viceversa, without problems.
</p>

<h4><a id="extract">Extract</a></h4>

<p>
In the <em>Actions</em> menu you can also find the <tt>Extract...</tt> item, 
that lets you set the parameters for data extraction:
</p>

<div>
<img class="shot" src="http://stegui.sourceforge.net/images/extract.png" alt="Dialog window for the Extract operation" />
<p class="caption">
Dialog window for the Extract operation
</p>
</div>

<p>
This dialog window is more simple than the one shown previously because there 
are less parameters to pass to Steghide in this case. It's necessary to choose 
a file from which to extract hidden data and, as in the previous case, it's 
possible to choose a passphrase to use for the operation and whether to 
overwrite the output file (in this case containing the hidden data that is 
extracted) if one with the same name exists.
</p>

<h4><a id="info">Information on files</a></h4>

<p>
From the <em>Info</em> menu it's possible to access the <tt>Get info...</tt> 
and <tt>Get open file info</tt> commands, used respectively to obtain 
information on any file and on the currently active open file that is visible 
in the main window:
</p>

<div>
<img class="shot" src="http://stegui.sourceforge.net/images/info.png" alt="Output window for the Info operation" />
<p class="caption">
Output window for the Info operation
</p>
</div>

<p>
Again, it's possible to select a passphrase to use to access the payload, that 
in this case won't be extracted but only analyzed to gather the required 
information. If no passphrase is selected, the front-end will still try to use 
an empty passphrase to access the data. From the same menu you can also run the 
<tt>encinfo</tt> command, which we mentioned in the previous pages, to view a 
list of cryptographic algorithms supported by the version of Steghide that is 
in use and of the modes of operation these algorithms can use.
</p>

<p>
From the <em>About</em> menu you can get information on the version of 
Steghide that is currently installed and read an excerpt of the license 
Steghide and SteGUI are licensed under (GNU/GPL). It should be noted also that 
the front-end provides two different graphic themes, and it's possible to use 
either one by selecting the corresponding item in the <em>Actions</em> menu. 
The screenshots shown in this page are based on the default FLTK theme which is 
also the default SteGUI theme, but here's an example image of a window using 
the <em>Plastic</em> theme for comparison:
</p>

<div>
<img class="shot" src="http://stegui.sourceforge.net/images/plastic.png" alt="An example of the Plastic theme" />
<p class="caption">
An example of the Plastic theme
</p>
</div>

<p class="footer">
<a href="download">Next</a> - <a href="steghide">Previous</a> - <a href="Home">Home</a>
</p>

<div>
<h5><em>&copy; 2005-2008 Nicola Cocchiaro</em></h5>
</div>

</body>
</html>
