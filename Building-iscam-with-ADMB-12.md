To build iSCAM, you will need to build ADMB from source. The requirements for this are:

* R version 4.0.2 (2020-06-22) or greater
* RTools version 4.0

Clone the ADMB repository: https://github.com/admb-project/admb

Make sure that the RTools path containing the **make.exe** command is on the **PATH**. For RTools 4.0 this will be **C:\rtools40\usr\bin**. To verify that it is correct, open a command window and type `where make`:

```
> where make
> C:\rtools40\usr\bin\make.exe
```
There may be other **make.exe**'s listed, but the first one **must** be the Rtools one.



