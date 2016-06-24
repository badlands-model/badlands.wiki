## pyBadlands-Companion

The [**companion**](https://github.com/badlands-model/pyBadlands-Companion/blob/master/README.md) contains a series of IPython notebooks to perform *post-processing* tasks useful to build **pyBadlands** input files.

Each of these notebooks is associated with an *Python classes* which could be quickly modified to design your own model. It could be use to understand how to develop simple *Python functions* to fit your own needs. The **Companion** classes source repository is available via [github](https://github.com/badlands-model/pyBadlands-Companion).

The easiest way to install and run the **Companion** is by installing the [Docker container](https://hub.docker.com/r/badlandsmodel/pybadlands-demo/). Some notes on installing the container on your operating system can be found [here](https://github.com/badlands-model/pyBadlands/wiki/Quick-install).  

## Structure

Each **Companion** [notebooks](https://github.com/badlands-model/pyBadlands-Companion/tree/master/pybadlands_companion) is associated with a Python class. We have chosen this structure to give you the transparency and opportunity to:

* clearly understand the creation and format of Badlands input file,
* perform some basic quantitative analyses of Badlands output file,
* easily design your own notebook and further improve this workflow.
 
If you have any suggestions or if you would like to share your own Badlands template with others, feel free to contact us, we will be happy to integrate your own workflow.

## pyBadlands output generation

**pyBadlands** uses [HDF5](https://www.hdfgroup.org/HDF5/) library for outputs generation. To read the **h5** files, the code creates a XML schema (*.xmf* files) that tells how the data stored in the H5 files need to be read. Then [**XDMF**](http://www.xdmf.org/) files format provides support for creation of an XML schema file that can be used to tell an application (such as [**Paraview**](http://www.paraview.org/download/) or Visit) how to read and reassemble HDF5 array data into higher level constructs.

<div align="center">
    <img width=250 src="https://github.com/badlands-model/Badlands-doc/blob/master/figures/output.png" alt="pyBadlands output folder" title="pyBadlands output folder."</img>
</div>

Above is a typical structure that you will find in any **pyBadlands** output folder:

- **h5** folder contains the HDF5 data, all the information computed by the model are stored in these files. You will have at least the _tin_ (surface) and _flow_ (stream network) dataset and also the _sed_ (stratigraphy) data if the stratal structure is computed in your simulation.
- **xmf** folder contains the XML files used to read the H5 files contained in the **h5** folder.
- the **XML** input file used to build this specific model.
- two **XDMF** files for the surface (**tin_series.xdmf**) and the flow network (**flow_series.xdmf**) which read the **xmf** files through time. These 2 files are the one you will use to look at your simulation results in either [**Paraview**](http://www.paraview.org/download/) or Visit.

## Post-processing

### Morpho & Hydrometrics analyses

[**Morphometrics**](http://nbviewer.jupyter.org/github/badlands-model/pyBadlands-Companion/blob/master/notebooks/Morphometrics.ipynb)  refers to quantitative description and analysis of the produced Badlands landforms which could be applied to a particular kind of landform or to drainage basins and large regions. The following suite of geomorphic attributes could be extracted:
- gradient: magnitude of maximum gradient
- horizontal curvature describes convergent or divergent fluxes
- vertical curvature: positive values describe convex profile curvature, negative values concave profile.
- aspect: direction of maximum gradient
- discharge: it relates to the drainage area

<div align="center">
    <img width=500 src="https://github.com/badlands-model/Badlands-doc/blob/master/figures/hydro.png" alt="hydro Badlands" title="examples of hydrometrics and morphometrics analyse with pyBadlands."</img>
</div>

[**Hydrometrics**](http://nbviewer.jupyter.org/github/badlands-model/pyBadlands-Companion/blob/master/notebooks/Hydrometrics.ipynb) refers to quantitative description and analysis of water surface. We will show how you can extract a particular catchment from a given model and compute for this particular catchment a series of paramters such as:
- river profile evolution based on main stream elevation and distance to outlet,
- Peclet number distribution which evaluates the dominant processes shaping the landscape,
- Chi parameter that characterizes rivers system evolution based on terrain steepness and the arrangement of tributaries,
- discharge profiles along the main catchment river

### Stratigraphic analyses

<div align="center">
    <img width=400 src="https://github.com/badlands-model/Badlands-doc/blob/master/figures/stratal.png" alt="stratal Badlands" title="stratal cross-section creation."</img>
</div>

When the stratigraphic structure is turned on in **pyBadlands** it is possible to:

- extract a [**cross-section**](http://nbviewer.jupyter.org/github/badlands-model/pyBadlands-Companion/blob/master/notebooks/stratalAnalyse.ipynb) and plot stratigraphic layers with systems tracts as well as wheeler diagram
- create for any given time step a [**3D stratal mesh**](http://nbviewer.jupyter.org/github/badlands-model/pyBadlands-Companion/blob/master/notebooks/stratalMesh.ipynb) -- VTK structured grid that could be open with either [**Paraview**](http://www.paraview.org/download/) or Visit.

## Further info

In addition, it is recommended to go through the Examples and to look at the provided input file to get a better understanding of the input format.

For additional information regarding how to set up a **pyBadlands** simulation, you can download the following [PDF](https://cloudstor.aarnet.edu.au/plus/index.php/s/q9JBXdm4QWFWFbB) version of our workshop slides.