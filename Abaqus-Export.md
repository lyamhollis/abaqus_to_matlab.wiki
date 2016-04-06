Four files are required for the exporting of data from Abaqus:

- run_outputs 

The only file that needs to be opened and edited. The .odb file location and the location for the outputting of the text files must be manually input to the code where prompted. The code then edits the other required codes based on these input strings.

- extract_coordinates

Does not need to be edited. Creates a text file which lists all the nodal coordinates in the model.

- report_time

Creates an .rpt file for each timepoint frame in the model and outputs the displacement in the x,y and z-coordinates at each node. The file is set up to deal with a transient simulation of FE, with outputs at 8 timepoints alone (each timepoint corresponds to a frame in the .odb file). A steady-state analysis outputs 2 frames, one for the real component of the displacement and one for the imaginary. The report_time file can be edited to cope with this by changing the range over which the for loop is operating over from 1-9 to 0-2.

- organise_time_files

Opens and removes unwanted information from the .rpt files, writes this information to a .txt file and deletes the intial .rpt files. Again this is set up for a transient analysis. To export steady-state data the range in the for loops should be changed from 1-9 to 1-3.
