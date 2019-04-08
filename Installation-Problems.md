We are still just learning best practices for installing *stray* on various systems. If you encounter an error not discussed below please open a new issue (listing your OS, c++ compiler versions). User feedback is very helpful for us in improving *stray*. 

## Installation Guidelines
While not strictly necessary, we recommend you edit the default Makevars (on Unix systems) located at `~/.R/Makevars` to include the following line
```
CXXFLAGS = -O3 -march=native
CXX11FLAGS= -03 -march=native
```
this will enable full compiler optimization and vectorization. 

This could also be done with the following code run directly in an R console:
```
dotR <- file.path(Sys.getenv("HOME"), ".R")
if (!file.exists(dotR)) dir.create(dotR)
M <- file.path(dotR, ifelse(.Platform$OS.type == "windows", "Makevars.win", "Makevars"))
if (!file.exists(M)) file.create(M)
cat("\nCXXFLAGS=-03 -march=native", 
      "CXX11FLAGS=-03 -march=native",
      file = M, sep = "\n", append = TRUE)
```

Whether or not this step is done, stray can be installed by following OS specific instructions below. 

## Mac OS
* Install Xcode Command Line Tools
* Make sure you have your makevars file set up to allow OpenMP (instructions [here](https://thecoatlessprofessor.com/programming/openmp-in-r-on-os-x/))
* Install *stray* using devtools (see below)

## Linux
* Use GCC version >= 7.3.0 (we know this works, earlier versions may as well, _4.9.3 seems to not work correctly - more details on this to come_)
* Install Stray via Devtools (see below)

## Windows
* Hang tight, we will get back to you. 

## Install Stray via devtools
``` r
devtools::install_github("jsilve24/stray", build_vignettes=TRUE)
```
Or to download the development version

``` r
devtools::install_github("jsilve24/stray", ref="develop", build_vignettes=TRUE)
```