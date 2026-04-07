# rstudio_scvi_python_singularity
This is a singularity definition file adapted from Dardel, and later modified to include SCVI and Jupter-lab.


# Rationale and need
Many HPCs - especially the ones dealing with sensitive data - do not have Docker support. To allevate this, I have modified RStudio singularity definition image to add SCVI and jupyter-lab, along with reticule so the analysis can be conducted using two different platforms from a single image.


## Prerequisites
-  Ubuntu or Linux OS based on the version that your HPC uses
-  [Singularity](https://docs.sylabs.io/guides/3.0/user-guide/installation.html)


## How to build (Tenative)
-  Build the def file using the command ```singularity build --fakeroot image.sif scvi_rstudio.def```
-  Move the image to your HPC
-  Run the image  -
   - To bash - ```singularity exec -B /path/to/directory:/path/inside/image image.sif bash```
   - To Rstudio - ```singularity exec -B /path/to/directory:/path/inside/image image.sif rstudio --no-sandbox ``` The --no-sandbox is important, else it freaks out
   - To Jupyer-lab - ```singularity exec -B /path/to/directory:/path/inside/image image.sif jupyter-lab ```

# To-do
- [ ] Set the image to generate renv by default
- [ ] Check if renv is portable and reproducible
- [ ] Check if the jupyer-lab integration is actually working
