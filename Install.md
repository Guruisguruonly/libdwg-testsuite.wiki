### Install libdwg
Visit [ https://sourceforge.net/projects/libdwg/files/latest/download ]( https://sourceforge.net/projects/libdwg/files/latest/download ) and download the latest tar.bz2 file.
Install as per the instructions given by libdwg.

### Allowing access to dwg-dxf from any location
sudo ln -s /path/to/libdwg-code/programs/dwg-dxf /usr/local/bin/

### Install Dependencies
`sudo apt-get install php php-pear`<br>
`sudo pear install Console_Table-1.3.0`

### Download libdwg-testsuite
Download the latest libdwg-testsuite-x.x.tar.bz2 file.

Install & Use libdwg-testsuite
tar xjf libdwg-testsuite-x.x.tar.bz2
cd libdwg-testsuite
php test.php -g /path/to/dwg/file -x /path/to/dxf/file
/path/to/dwg/file refers to a .dwg extension file created using any CAD software.
/path/to/dwg/file refers to a .dxf extension file created by exporting the .dwg file as .dxf using any CAD software.