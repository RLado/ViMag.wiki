# Initial setup

### Linux 
- Run the packaged executable

### Windows
- Install Microsoft Visual C++ Redistributable from [here](https://aka.ms/vs/16/release/vc_redist.x64.exe) (if not installed already)
- Run the packaged executable

<img src="https://user-images.githubusercontent.com/25719985/203719551-2c350c43-6a67-4961-afd5-48ab531ddb97.png" width="600px"></img>
# Use instrucctions

To start working with ViMag import a video file using the *File>Import video* menu or click the import icon in the left:

<img src="https://user-images.githubusercontent.com/25719985/203530586-c6216f03-5cdb-4226-bdd1-7cd3635ce857.png" width="600px"></img>

A dialog will open and let you select your desired video file(s). It is advised that input videos be recorded using a tripod and be no longer than 10 seconds approx.

Next, add slices to the areas in which you want to monitor vibration. This areas must have a contrasting color from the background. To add slices switch *Slice Mode* on by clicking the button. Then click once on the video to define the first point of the slice and again to define a second. Now your first slice should appear on screen. 

<img src="https://user-images.githubusercontent.com/25719985/203531232-98eb8e3f-d559-4c7d-8ba7-fa83923ff05f.png" width="600px"></img>
<img src="https://user-images.githubusercontent.com/25719985/203531284-d5542d4e-17af-4665-8d01-5761acf24d18.png" width="600px"></img>

Note that you may click on the left navigation bar to unfold its contents. Further, right clicking each item will allow you to rename or delete the entry. When video items are double clicked they appear on the main window video player.

<img src="https://user-images.githubusercontent.com/25719985/203531424-59c9509b-3898-46b2-a7f4-e0d2bb11a27b.png" width="600px"></img>

Once the slices have been defined it is time for motion magnification computation. Save your project as a **.vl** file and click the cog icon on the left. The icon should spin until calculation is finished. (This may take several minutes)

<img src="https://user-images.githubusercontent.com/25719985/203531613-ba0a7f18-77c7-4946-b65c-45cc747fa1e7.png" width="600px"></img>

Once the calculation is finished unfold the bottom menu to see the magnified slices.

<img src="https://user-images.githubusercontent.com/25719985/203531979-dffe4e3f-666c-4dad-a31e-51f97d31f13a.png" width="600px"></img>

To obtain a numeric signal out of an image you must tell ViMag which colors define the upper and lower bounds of the signal. This can be done by clicking on the image twice, once for upper and a second time for lower. In scenarios like the one on the following picture you might click twice on the white line. Take as many attempts as you need to get a good signal, test the available tunnig parameters.

<img src="https://user-images.githubusercontent.com/25719985/203532454-595fbe58-1ef3-4090-87a9-4bd0bdc090a8.png" width="600px"></img>

Once a good signal has been obtained. You may compute the FFT by clicking the compute button. Note that changing the FFT parameters require FFT recalculation.

<img src="https://user-images.githubusercontent.com/25719985/203532581-f083cba2-af91-4cf2-a508-376fe55077ba.png" width="600px"></img>

If you need the raw data used by the application you may find it in the folder *[name of the project]_data* once the project has been saved.
