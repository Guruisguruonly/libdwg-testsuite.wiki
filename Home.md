Welcome to the libdwg-testsuite wiki!

### Need for Testsuite
libdwg can read DWG files but with few errors. This testsuite can locate errors and create benchmarks for accuracy in reading DWG files.
### Basic Working of Testsuite
libdwg has a program dwg-dxf which converts dwg files to dxf files.
Testsuite requires two input files. First a DWG file and second a corresponding DXF file created using any popular CAD software. Testsuite will convert DWG file to its own DXF file using dwg-dxf program bundled along with libdwg and it will compare the two dxf files.

![](https://sourceforge.net/p/libdwg-testsuite/wiki/Home/attachment/LIBDWGTESTSUITE-SCHEMATIC-01.png)

### Screenshot
![](https://a.fsdn.com/con/app/proj/libdwg-testsuite/screenshots/Screenshot.png)