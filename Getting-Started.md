Getting started with *rpv-web* is fairly simple. Just download a precompiled build from the [release section](https://github.com/qtc-de/rpv-web/releases) of the project and extract it on your machine. Make sure that the *rpv-web* executable (e.g. `rpv-web-x64.exe`) is positioned next to the `dist` folder. If everything is ready, launch the *rpv-web* executable. *Windows* probably asks whether you want to allow the application to open a port. You can safely click on deny here, as *rpv-web* needs only to be accessible from localhost. Now launch your browser (*rpv-web* was tested for *Chrome* and *Firefox*) and visit <http://localhost:8000>. If everything works correctly, you should see something similar to this:

![image](https://github.com/qtc-de/rpv-web/assets/49147108/dc00a26c-6d19-45ca-9c8b-a1c891da6461)

From here, the user interface should be quite self explanatory. Just click on processes or *RPC* interfaces to investigate them. Detailed *RPC* information will be shown on the right hand side of the user interface, as demonstrated by the following screenshot:

![image](https://github.com/qtc-de/rpv-web/assets/49147108/4f67c47d-8178-4d1e-8a14-4543e85bf163)

Some fields within the *RPC* information can be double clicked to make them editable. This allows you to assign symbol names during runtime. The UI temporary saves these symbol names and allows you to either save them to a local file, or to sync them with the symbol file used by the *rpv-web* executable (by default *rpv-web* uses the symbol file `rpv-web-symbols.toml` within the same directory as the executable).

![image](https://github.com/qtc-de/rpv-web/assets/49147108/61ddbcdf-dcb3-46fa-8507-2453bd734dce)

You can even add notes to *RPC* interfaces and methods that are stored within the *symbol file*:

![image](https://github.com/qtc-de/rpv-web/assets/49147108/350e7534-5082-4df8-995b-e0e52a9a5cd3)

The *RPC* interface overview can also be right-clicked to open a context menu. This allows to decompile the targeted *RPC* interface:

![image](https://github.com/qtc-de/rpv-web/assets/49147108/dea52e84-6756-4d5d-b7ca-2f85c30fca60)