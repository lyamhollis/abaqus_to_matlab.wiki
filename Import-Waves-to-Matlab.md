Waves can be imported to Matlab using the import_wave function. This also calls on the import_time and import_coords functions.

This reads the text output from the .odb file and interpolates to a coordinate systems defined by the user within the model. The input for the function are the limits of the coordinate system in the x, y and z directions input as:

x = [x_lower,x_upper];
y = [y_lower,y_upper];
z = [z_lower,z_upper];

The output will be in 5 parallel planes in one these directions. The function will always output these planes in the z-direction, but this does not necessarily be defined as the z-direction by the user. For this direction, the lower and upper limit should be set as equivalent to one another e.g. for the 5 parallel planes in the y-direction:

x = [0,0.1];
y = [0.5,0.5];
z = [0.1,0.1];

for a pixel size of 0.001 would return a 100x100x5 object through the import_wave function.

The import_wave function will output 5 workspaces, each corresponding to a different voxel size. These correspond to 1, 1.5, 2, 2.5 and 3mm based on the units in Abaqus being defined in metres. Each workspace will contain six variables. wx, wy and wz are 4-D objects with dimensions x,y,z,t and represent the wave x,y, and z wave displacments at each point in the user defined coordinate system. cwx, cwy and cwz are the 3-D (x,y,z) complex wave images in the frequency domain.


