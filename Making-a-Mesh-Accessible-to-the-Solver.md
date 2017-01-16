The solver only accepts finite element meshes saved in the Dune Grid Format (DGF). A Matlab function _dune_exporter_, to write a mesh to this format is provided in the folder PEITS_root/PEITS/dune-peits/matlab. It takes seven arguments:

* Nodes - an Nx3 matrix with the coordinates in meters, where N is the number of nodes.

* Tetra - a Tx4 matrix defining the T tetrahedra by their four nodes.

* sigma - a Tx1 matrix with the conductivity value in Sm^-1 or tissue index for each element. If it is an integer it is interpreted as a tissue index and assigned a conductivity value that is set in the conductivities file specified in the parameter file.

* filepath - the path where the file should be saved to, i.e. ‘/home/username/PEITS/dune-peits/data/‘.

* filename - the name of the new mesh, e.g. ‘new_mesh.dgf‘.

* electrodepositions - an Ex3 matrix with the approximate coordinates of the E electrodes in meters.

* groundposition - a 1x3 vector with the approximate coordinates of where a node should be set to ground.

The _dune_exporter_ function writes three files, the DGF file with the mesh, a _param_new_mesh_ file with mesh specic parameters and an _electrode_positions_new_mesh_ file with the precise electrode positions. The precise electrode positions are used by the solver to find surface triangles that have their center within a surrounding sphere. If the electrode movement Jacobian should be computed, then the function _generate_surface_coords_ can be used to create the
surface coordinate system (eps and d have to be adapted to the mesh resolution), which can then be written into a text file (e.g. fprintf). The name of the surface coordinate file then needs to be updated in the mesh specific parameter file _param_new_mesh_.