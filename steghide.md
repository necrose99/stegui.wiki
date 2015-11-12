<meta name="keywords" content="steganography, Steghide, digital images, digital audio, BMP, Bitmap, JPG, Jpeg, AU, WAV, Wave, text editor, encryption" />
    <meta name="description" content="SteGUI homepage" />
    <meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1" />
    <link type="text/css" rel="stylesheet" title="SteGUI style" href="styles/style.css" />
    <title>SteGUI - Steghide</title>
  </head>

<body>
<h2>Steghide</h2>

<p class="footer"></p>

<p>
<a href="http://steghide.sf.net">Steghide</a> is a Steganography utility 
written in C++ for Linux and Windows, released under the GNU/GPL license. It 
lets users exploit Windows Bitmap and JPEG images (with the 
<a href="http://www.ijg.org/">Libjpeg</a> library) and Windows Wave and 
Sun/NeXT AU audio files as cover files; any kind of file may instead be used 
as the payload. Data in the payload may be encrypted (using the libraries 
<a href="http://mcrypt.sourceforge.net/">MCrypt</a> and 
<a href="http://mhash.sourceforge.net/">MHash</a>) and compressed (thanks to 
the <a href="http://www.gzip.org/zlib/">Zlib</a> library). In addition to the 
data proper it is also possible to include in the stego file the payload file 
name and a checksum to verify the integrity of extracted data.
</p>

<p>
The cryptography algorithm used per default is Rijndael with 128-bit keys 
(which constitutes the Advanced Encryption Standard, or AES) in <em>cipher 
block chaining</em> mode. It is in any case possible to select any algorithm 
among 18 possibilities, each of which may operate in various modes. To have a 
complete list of the algorithms and modes of operation you can run 
<tt>steghide --encinfo</tt>; supported algorithms at the time of writing 
(Steghide 0.5.1) are shown in the following table.
</p>

<div class="center">
<table class="outer" cellpadding="10">
	<tr>
		<td class="head"><strong>Algorithm</strong></td>
		<td class="head"><strong>Supported modes of operation</strong></td>
	</tr>
	<tr>
		<td class="head">
		<table class="inner">
			<tr><td class="head">cast-128</td></tr>
			<tr><td class="head">gost</td></tr>
			<tr><td class="head">rijndael-128</td></tr>
			<tr><td class="head">twofish</td></tr>
			<tr><td class="head">cast-256</td></tr>
			<tr><td class="head">loki97</td></tr>
			<tr><td class="head">rijndael-192</td></tr>
			<tr><td class="head">saferplus</td></tr>
			<tr><td class="head">des</td></tr>
			<tr><td class="head">rijndael-256</td></tr>
			<tr><td class="head">serpent</td></tr>
			<tr><td class="head">xtea</td></tr>
			<tr><td class="head">blowfish</td></tr>
			<tr><td class="head">rc2</td></tr>
			<tr><td class="head">tripledes</td></tr>
		</table>
		</td>
		<td class="mode" align="center">cbc, cfb, ctr, ecb, ncfb, nofb, ofb</td>
	</tr>
	<tr>
		<td class="head">
		<table class="inner">
			<tr><td class="head">arcfour</td></tr>
			<tr><td class="head">wake</td></tr>
			<tr><td class="head">enigma</td></tr>
		</table>
		</td>
		<td class="mode" align="center">stream</td>
	</tr>
</table>
<p class="caption">Cryptographic algorithms and modes of operation as supported by Steghide</p>
</div>

<h3><a id="funz">Steghide features</a></h3>

<p>
Command line syntax for Steghide is quite simple; the base structure is the following:
</p>

<div class="box">
<pre>
	steghide command [ arguments ]
</pre>
</div>

<p>
Possible commands are <tt>embed</tt>, <tt>extract</tt>, <tt>info</tt>, 
<tt>encinfo</tt>, <tt>version</tt>, <tt>license</tt>, <tt>help</tt>. 
We mentioned <tt>encinfo</tt> above and the last three should be pretty 
obvious; we explain the others, which constitute the heart of Steghide, below.
</p>

<h4><a id="embed">Embed</a></h4>

<p>
The <tt>embed</tt> command is used to insert a payload inside a cover file. In 
addition to cryptography and the checksum we mentioned, you can also protect 
your data with a passphrase, that will be requested on extraction. In this 
phase you can also choose the level of compression to use for the payload, 
among the nine provided by the <a href="http://www.gzip.org/zlib/">Zlib</a> 
library, as well as the cryptographic algorithm and mode of operation. It is 
not mandatory to include the payload file name, nor the checksum; it may be 
useful not to, when the usable space in the cover file is an issue.
</p>

<p>
An example of usage of the <tt>embed</tt> command follows:
</p>

<div class="box">
<pre>
	$ steghide embed -cf picture.jpg -ef secret.txt
	Enter passphrase:
	Re-Enter passphrase:
	embedding "secret.txt" in "picture.jpg"... done
</pre>
</div>

<p>
In the example the file <tt>secret.txt</tt> (embed file) is hidden inside the 
<tt>picture.jpg</tt> file (cover file). No other flags are specified, so the 
payload is compressed and encrypted by default (with AES) and the embedded 
file name is added to the payload together with the checksum. In this case 
the <tt>picture.jpg</tt> file at the end of the operation contains the 
payload; it is also possible to leave the original cover file as it is and 
make a copy that contains the payload, by adding the argument <tt>-sf 
filename</tt>. The passphrase is also specifiable on the command line with the 
parameter <tt>-p</tt>, allowing the use of this command also in 
non-interactive contexts.
</p>

<h4><a id="extract">Extract</a></h4>

<p>
The <tt>extract</tt> command is used to extract the payload from the stego 
file produced. Again usage is very simple, and there are less parameters that 
can be passed to the executable; you have to specify the name of the file 
from which to attempt extraction and optionally a passphrase, that will be 
requested interactively otherwise. It's possible to choose the name of the 
output file the payload will be saved to:
</p>

<div class="box">
<pre>
	$ steghide extract -sf picture.jpg -xf secret.txt
	Enter passphrase:
	wrote extracted data to "secret.txt".
</pre>
</div>

<h4><a id="info">Info</a></h4>

<p>
The last fundamental command is <tt>info</tt>. With it it becomes possible to 
gather information on any file among the supported types, like for example to 
find out about capacity: it can thus be useful before an <tt>embed</tt>, to 
verify that the chosen cover file may adequately contain the payload to be 
hidden. The <tt>info</tt> command may optionally return information on the 
hidden contents if it is provided the passphrase used during an <tt>embed</tt>. 
The next example should make this more easily understandable:
</p>

<div class="box">
<pre>
	$ steghide info received_file.wav
	"received_file.wav":
	  format: wave audio, PCM encoding
	  capacity: 3.5 KB
	Try to get information about embedded data ? (y/n) y
	Enter passphrase:
	  embedded file "secret.txt":
	    size: 1.6 KB
	    encrypted: rijndael-128, cbc
	    compressed: yes
</pre>
</div>

<p>
In this example the passphrase is provided interactively but, again, it's 
possible to use the <tt>-p</tt> parameter. Information returned about the 
payload are the name of the hidden file (if included during an <tt>embed</tt>), 
its size, the cryptographic algorithm used and whether it's compressed or not.
</p>

<h3><a id="tecniche">Techniques employed</a></h3>

<p>
The following paragraph explains how Steghide works internally, and is taken 
from the Steghide manual page:
</p>

<p>
<em>
Steghide uses a graph-theoretic approach to Steganography. You do not need to 
know anything about graph theory to use Steghide and you can safely skip the 
rest of this paragraph if you are not interested in the technical details. The 
embedding algorithm roughly works as follows: at first, the secret data is 
compressed and encrypted. Then a sequence of positions of pixels in the cover 
file is created based on a pseudo-random number generator initialized with the 
passphrase (the secret data will be embedded in the pixels at these positions). 
Of these positions those that do not need to be changed (because they already 
contain the correct value by chance) are sorted out. Then a graph-theoretic 
matching algorithm finds pairs of positions such that exchanging their values 
has the effect of embedding the corresponding part of the secret data. If the 
algorithm cannot find any more such pairs all exchanges are actually performed. 
The pixels at the remaining positions (the positions that are not part of such 
a pair) are also modified to contain the embedded data (but this is done by 
overwriting them, not by exchanging them with other pixels). The fact that 
(most of) the embedding is done by exchanging pixel values implies that the 
first-order statistics (i.e. the number of times a color occurs in the picture) 
is not changed. For audio files the algorithm is the same, except that audio 
samples are used instead of pixels.
</em>
</p>

<p class="footer">
<a href="frontend.html">Next</a> - <a href="intro.html">Previous</a> - <a href="index.html">Home</a>
</p>

<div>
<h5><em>&copy; 2005-2008 Nicola Cocchiaro</em></h5>
</div>