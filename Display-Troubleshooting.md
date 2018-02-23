(Written 2/23/2018)

The display architecture for Altair 2.0 is still evolving. Display happens via Javascript, and so the frontend you're using (whether Jupyter notebook, JupyterLab, Nteract, etc.) needs to know which Javascript libraries to load in order to display figures.

As of 2/23/2018, the display only seems to work with JupyterLab, and only if the appropriate extension is installed. We will address other frontends soon. To display figures, do the following:

1. Install the latest version of JupyterLab:

   ```
   $ conda update jupyterlab
   ```

2. Install the ``vega3`` JupyterLab extension:

   ```
   jupyter labextension install @jupyterlab/vega3-extension
   ```

3. Run Jupyterlab, and Altair chart objects should display graphically, rather than just a simple text repr.