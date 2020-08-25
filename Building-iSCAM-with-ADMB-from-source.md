To build iSCAM, you will need to build ADMB from source. The requirements for this are:

* R version 4.0.2 (2020-06-22) or greater
* RTools version 4.0

Clone the ADMB repository: https://github.com/admb-project/admb

Make sure that the RTools paths containing the **make** and newest **g++** command are on the **PATH**. For RTools 4.0 this will be `C:\rtools40\usr\bin` and `C:\rtools40\mingw64\bin`. To verify that they is correct, open a command window and type `where make` (on MAC or Linux, type `which make`):
```
> where make
> C:\rtools40\usr\bin\make.exe
```
and `where g++`:
```
> where g++
> C:\rtools40\mingw64\bin\g++.exe
```
There may be other **make** and **g++** locations listed, but the first one **must** be the Rtools one.

In a command window, make sure you are in the ADMB root directory and type `make`. It will take about 30-40 minutes to build ADMB from source.

Once ADMB has built successfully, set up your environment variables so that you can compile iSCAM. You must have an environment variable called `ADMB_HOME` which contains the path where you cloned the ADMB source. For me this is `C:\github\admb`.
The `PATH` environment variable must also contain `%ADMB_HOME%`.



