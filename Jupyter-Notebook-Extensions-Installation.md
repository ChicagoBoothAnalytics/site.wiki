__Dependency__: this assumes you have installed [__`Anaconda Python` v2.7__](https://github.com/ChicagoBoothAnalytics/site/wiki/Anaconda-Python-Installation).

[__`Jupyter`__](http://jupyter.org), a generalized successor to `iPython`, is an interactive notebook environment for scientific computing.

To enhance your user experience, you may install a number of extensions to `Jupyter`.

`Git`-clone this [__`Jupyter` Notebook Extensions repo__](https://github.com/ipython-contrib/IPython-notebook-extensions) down to a local folder named __`IPython-notebook-extensions`__ on your machine.

Launch a command-line terminal window and navigate to the cloned folder, then run the following commands:

- __`python setup.py install`__
- __`cd ..`__
- __`conda build IPython-notebook-extensions`__
- __`conda install nbextensions`__
