__Dependencies__: make sure you have:

- installed [__`Anaconda Python` v2.7__](https://github.com/ChicagoBoothAnalytics/site/wiki/Anaconda-Python-Installation);
- installed [__`R`__](https://github.com/ChicagoBoothAnalytics/site/wiki/R-Installation);
- `Git`-cloned [Chicago Booth Analytics's `Software` GitHub repo](https://github.com/ChicagoBoothAnalytics/Software) down to a local folder on your machine.

Launch a command-line terminal window and navigate to the __`<path to the cloned Software folder>/R`__ folder, then run the command:

- __`Rscript Install-JupyterIRKernel.R`__.

Run the command __`jupyter kernelspec list`__ to verify that the `iR` kernel is among those listed.


# Alternative installation through `Anaconda`

The fabulous team at Continuum Analytics has recently released a bundle of `R` software that can be used with the `Jupyter Notebook`. You can install the __`R-Essentials`__ bundle simply by running command:
- __`conda install -c R R-Essentials`__
