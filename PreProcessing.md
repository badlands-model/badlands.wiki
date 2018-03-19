## pyBadlands-Companion

The [**companion**](https://github.com/badlands-model/pyBadlands-Companion/blob/master/README.md) contains a series of IPython notebooks to perform *post-processing* tasks useful to build **pyBadlands** input files.

Each of these notebooks is associated with an *Python classes* which could be quickly modified to design your own model. It could be use to understand how to develop simple *Python functions* to fit your own needs. The **Companion** classes source repository is available via [github](https://github.com/badlands-model/pyBadlands-Companion).

The easiest way to install and run the **Companion** is by installing the [Docker container](https://hub.docker.com/r/badlandsmodel/pybadlands-demo-dev/). Some notes on installing the container on your operating system can be found [here](https://github.com/badlands-model/pyBadlands/wiki/Quick-install).  

## Structure

Each **Companion** [notebooks](https://github.com/badlands-model/pyBadlands-Companion/tree/master/pybadlands_companion) is associated with a Python class. We have chosen this structure to give you the transparency and opportunity to:

* clearly understand the creation and format of Badlands input file,
* perform some basic quantitative analyses of Badlands output file,
* easily design your own notebook and further improve this workflow.
 
If you have any suggestions or if you would like to share your own Badlands template with others, feel free to contact us, we will be happy to integrate your own workflow.

## Gridded input structure

**pyBadlands** main calculations are performed on a *triangular irregular network* (**TIN**). However the code performs its own triangulation based on regularly defined dataset (topography grid, rain maps, tectonic maps...). In that way the user is only required to provide some simple regularly spaced dataset. The only requirement is to follow a specific order for the declaration of each nodes values (XYZ coordinates, precipitation rates, displacement fields, ...).
 
<div align="center">
    <img width=300 src="https://github.com/badlands-model/Badlands-Code/blob/master/badlands-doc/figures/meshIDs.png" alt="mesh Badlands" title="mesh nodes indexing for Badlands input files."</img>
</div>

The order starts from the lower left corner to the upper right corner based on a row-wise indexing (along the X-axis first) as shown in the figure above. 

<div align="center">
    <img width=350 src="https://github.com/badlands-model/Badlands-Code/blob/master/badlands-doc/figures/tin.png" alt="TIN Badlands" title="internal regridding of regular input to TIN."</img>
</div>

From the regular grid, the **TIN** is then created within **pyBadlands** with a resolution which is at max equal to the regular grid resolution provided by the user but which could be down-sampled if the `<resfactor>` is used in the [XML grid structure](https://github.com/badlands-model/pyBadlands/wiki/XMLinput#grid-structure). 

## Pre-processing notebooks

The pre-processing notebooks will help you to create:
+ surface grids for generic ([simple geometrical model](http://nbviewer.jupyter.org/github/badlands-model/pyBadlands-Companion/blob/master/notebooks/topoCreate.ipynb)) and real (based on [etopo1](http://nbviewer.jupyter.org/github/badlands-model/pyBadlands-Companion/blob/master/notebooks/etopoGen.ipynb)) topographic/bathymetric dataset,
+ sea level fluctuations file (using [Haq curve](http://nbviewer.jupyter.org/github/badlands-model/pyBadlands-Companion/blob/master/notebooks/curveHaq.ipynb) or [building your own one](http://nbviewer.jupyter.org/github/badlands-model/pyBadlands-Companion/blob/master/notebooks/seaLevel.ipynb)) to look at the impact of sea-level change on landscape dynamics,
+ horizontal (uplift/subsidence) displacement maps to study landscape response to tectonic forces [notebook](http://nbviewer.jupyter.org/github/badlands-model/pyBadlands-Companion/blob/master/notebooks/topoTec.ipynb). 
+ [regridding notebook](http://nbviewer.jupyter.org/github/badlands-model/pyBadlands-Companion/blob/master/notebooks/regridInput.ipynb) for refining intial input file.

## Further info

In addition, it is recommended to go through the Examples and to look at the provided input file to get a better understanding of the input format.

For additional information regarding how to set up a **pyBadlands** simulation, you can download the following [PDF](https://cloudstor.aarnet.edu.au/plus/index.php/s/q9JBXdm4QWFWFbB) version of our workshop slides. 