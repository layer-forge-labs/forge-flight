ForgeFlight

Put it on a web page
--------------------
Copy this whole folder to your site. It runs from any folder of it.

Try it on this computer
-----------------------
Opening index.html from the folder does not work: browsers only run it from a web address. In this folder run
python3 -m http.server 8000
and open http://localhost:8000

What is in it
-------------
index.html, assets/   the simulator
aircraft/             the airplanes, a folder for each and in it one for each size: figures, colors and a simplified
                      model, inside and out. The files to print them are not here.
Add ?aircraft=geebee (one of the folders in aircraft/) to the address to start with that airplane, and &size=1100 (one of
the folders in it) for a size.
