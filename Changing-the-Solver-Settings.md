Regularly used settings are definned in dune-peits/data/parameter. The most important
settings are the following:

* fem.io.loadPartitions - if the used mesh was already partitioned (in a previous run) this should
be set to true, if the mesh is used for the first time set to _false_.

* fem.io.do_elec_volts - if the measured boundary voltages should be saved into a binary
file or not.

* fem.io.do_jacobian - if the Jacobian matrix is computed and saved into a binary file.

* fem.io.do_electrode_jacobian - if the electrode movement Jacobian is computed and appended to the Jacobian matrix binary file.

* mesh - the mesh that is used

* fem.io.load_sigma_separately - if this is set to true, then the conductivities of the mesh are loaded from a separate file specified in the next setting.

* fem.io.separate_sigma_file - the binary file with the conductivity values for all elements.

* conductivities - a file containing the conductivities for the different tissues in the mesh.

* petsc.preconditioning.method - which preconditioner should be used. Useful options are ml, hypre and as a direct solver mumps.

* petsc.kspsolver.method - which solver should be used (default is conjugate gradients).

* poisson.solvereps - precision of solutions.

* poisson.solveriter - maximum iterations of the solver.

* current.protocol - the injection and measurement protocol file to be used.

* mesh.perturbation - true if a spherical perturbation should be simulated.

* mesh.perturbation.multORabs - if the conductivity of the perturbation should be a multiplication of the normal conductivity or an absolute value.

* mesh.perturbation.value - the value that is either multiplied by the normal conductivity of the relevant elements or assigned as their conductivity.

* mesh.perturbation.radius - the radius of the perturbation in millimetres.

* mesh.perturbation.pos_C - the C-coordinate of the perturbation in meters.


Rarely changed settings are defined in dune-peits/data/standardparams. Some useful ones are:

* write.vtk - writes the solution of the first protocol line into a vtk file for illustration. This is also helpful to visually evaluate the result of the Zoltan load-balancing, since the additionally saved rank variable encodes the partitions.

* output.print_electrode_voltages - prints the electrode areas and voltages of each protocol step into the terminal. This is useful to spot mistakes in the electrode assignment.

* fem.io.write_only_measured_voltage - there are two modes in which the electrode voltages can be written to the binary file. If this variable is set to true, then for each protocol step only the voltage measured between the two defined measurement electrodes is written. If it is false, then all electrode potentials are written.

* fem.uniform_conductivity - if true, then the conductivities of the mesh are overwritten by a constant value which is defined in fem.uniform_conductivity_value.

* contact.impedance - the contact impedance of the electrodes, given in Ohm. This will internally be multiplied with the electrode area.

* input.current - the current level in given in Amps.

* electrode.diameter - the diameter of the electrodes in millimetres.