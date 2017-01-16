All binary files the solver writes have a timestamp in their name for identication. The _electrodevoltagesTIMESTAMP.bin_ file can be loaded in Matlab with the function _PEITS_root/PEITS/dune-peits/matlab/load_electrode_voltages_binary.m_. The Jacobian matrix has to be read in Matlab using the following four steps:

    [ elementID, unsorted_sigma ] = load_sigma_vector_binary(‘sigmavectorTIMESTAMP.bin‘);
    unsorted_jacobian = load_jacobian_binary(‘jacobianTIMESTAMP.bin‘);
    jacobian = zeros(size(unsorted_jacobian));
    jacobian(:,elementIDs) = unsorted_jacobian;

The sorting is necessary because Dune rearranges the elements when loading the mesh. Thus,both the columns of the Jacobian matrix and the entries in the vector with the conductivity values of the elements have to be sorted to match the original mesh.