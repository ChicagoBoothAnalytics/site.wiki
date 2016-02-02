__Dependencies__: make sure you have got [__`Anaconda Python` v.27__](https://github.com/ChicagoBoothAnalytics/site/wiki/Anaconda-Python-Installation) and [__`Scala`__](https://github.com/ChicagoBoothAnalytics/site/wiki/Scala-Installation) installed.

So [__here__](https://github.com/alexarchambault/jupyter-scala) to download a compressed copy of the `Jupyter-Scala` installer appropriate for your version of `Scala` (v10 / v11). Unpack / unzip the compressed file.

Launch a new command-line terminal window and navigate to the __`<path to Jupyter-Scala installer folder>/bin`__ folder, and run command: __`jupyter-scala`__

- if you encounter the "Permission denied" error, then run command __`chmod 777 jupyter-scala`__, then re-run the above command.

Run the command __`jupyter kernelspec list`__ to verify that the `Scala` kernel is among those listed.
