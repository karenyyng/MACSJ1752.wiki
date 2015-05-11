# 1 Preprocessing of Subaru FITS RGB images 

## Prerequisites
* `FTOOLS` - install `FTOOLS` from the source code of
 [`HEASOFT`](http://heasarc.gsfc.nasa.gov/lheasoft/download.html), read
 the installation manual and alias the command `heainit` 

* `APLpy` - for plotting and rotating the RGB FITS image later on for
publication


# Steps of cropping the Subaru `FITS` image  
At command line, initialize the `HEASOFT` software paths.
`ftcopy` is the specific utility that we need.  
```sh
$ heainit
$ fgui  # get a list of all the tools in a GUI
$ ftcopy  # but you can start ftcopy from the commandline   
$ fhelp ftcopy  # if you need help 
```

# find the center of the Subaru field of view (FoV)
* cut out 15 arcmin radius circle from the center [von der Linden](arxiv.org/abs/1208.0597v2)
* center of the FoV can be found in one of the `.ope` files


 
