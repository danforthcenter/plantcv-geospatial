# Contrbution to PlantCV-Geospatial

!!! note 
    PlantCV-Geospatial is an add-on package to PlantCV so please first refer to the main package's [contributing guide](https://plantcv.readthedocs.io/en/latest/CONTRIBUTING/) for the majority of the information on what and how to contribute to either project (including but not limited to reporting bugs, requesting new features, add/revise documentation, and adding tutorials). 

## Overview Of What To Contribute to PlantCV-Geospatial vs. Other Packages 

This document aims to give an overview of what to contribute to PlantCV-Geospatial, and guidelines to
decide which repository is the most appropriate place for new features. Please 
[create an issue in GitHub](https://github.com/danforthcenter/plantcv-geospatial/issues) assuming one
does not already exist.

Functions in the Geospatial toolbox are specific to UAV, satellite, and other types of 
georeferenced data. 

## Adding New PlantCV-Geospatial Tutorials

We are always looking for new examples of how people are applying PlantCV to their research and how the community is making use of geospatial image analysis.
If you have a workflow that you would like to share then you can send us a Jupyter Notebook and any required sample data or you can directly contribute your tutorial (see below). These instructions also apply to updating existing tutorials.

If you would like to contribute a geospatial tutorial please use our [PlantCV Geospatial Tutorial Template](https://github.com/danforthcenter/plantcv-geospatial-tutorial-template) to get started so that your code can be tested automatically even when using Napari viewers.

### Creating Your Tutorial Repository <a name="repo"></a>

1. Create a new repository on GitHub. To prepopulate your repository with the file layout we recommend, you can import our 
tutorial template from [`https://github.com/danforthcenter/plantcv-tutorial-template`](https://github.com/danforthcenter/plantcv-geospatial-tutorial-template)

2. If you don't import the tutorial template when you make your repo initially you can [clone](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) the
[tutorial template repository](https://github.com/danforthcenter/plantcv-geospatial-tutorial-template) and copy the files and folders
from the template repository to your tutorial repository.

3. Update the `README` and `index.ipynb` files with your tutorial content, including data (generally in the `img` directory). You should not need to change the `tests` directory, which is set up to test the notebook on github actions as part of our continuous integration pipeline.

4. Add an image called `tutorial_card.png` to the repo, this will be used on the gallery webpage. The image should be
approximately square and have a width of 200px.

5. Follow the template instructions to create buttons in the README

6. Commit the changes to your tutorial GitHub repository

7. To cite your tutorial in a publication or presentation you can connect your repository to
[Zenodo to get a DOI](https://help.zenodo.org/docs/github/archive-software/github-upload/).

8. Email the dev team at `plantcv@danforthcenter.org`, or open an issue [here](https://github.com/danforthcenter/plantcv-geospatial/issues) so that we can add you to our contributor list and put your tutorial in the PlantCV Tutorial Gallery.
