Welcome to the Packing-Fraction-of-Proteins wiki!  
Most of this information is found in the README file, but additional details and errors are shown here, as well as details of the algorithm used and different applications


***
# Set Up and Running Instructions

Notes:
1. To change the atom sizes used, edit line 12 of preprocess_pdb_parameters.py to take a different list
	or change the values in asizes_9.csv
2. If errors occur during preprocessing, check for locations in the PDB where the columns run together
	This typically occurs between atom type and res name when their is a B type (BASP, etc)
3. tasklist.sh and process.sh will be rewritten every time you run the script


Steps to set up locally (and then run on cluster):
For initial run:
1. Install Tesselation package (https://github.com/wackywendell/tess/blob/master/README.rst). This is a Python package used to created the Voronoi Cells  
`pip install --user tess`

For all runs, local tasks:
1. Download PDB files to folder1
2. Create list of PDB codes, 1 per row: pdb_list.txt, stored in same folder as the packing fraction code
3. Make sure that preprocess_pdb_parameters.py will use the correct atom sizes
4. Run bash_edge_code_script_local.sh  
	`bash bash_edge_code_script_local.sh pdb_list.txt folder1 X c1_folder c2_folder`
	- pdb_list.txt: list of PDB codes, in same folder as this code
	- folder1: folder containing PDBs
	- X: replace by integer stating number of PDBS in PDB file list
	- c1_folder: full path to cluster folder that will contain volume code
	- c2_folder: full path to cluster folder that will contain PDB data
5. Step 4 will produce tasklist.sh as well as *_H.pdb, *.txt and *_vor.txt files for each PDB
	- Transfer *.txt files to c2_folder on the cluster
	- Transfer tasklist.sh to your home directory on the cluster. 
	- tasklist.sh contains 100 tasks for each PDB. Each will take about 20 minutes to run
        - If you only need atomic volumes (not surface/core designations) you can just run 10 tasks instead of 100
6. Transfer volume_10to8_regular_quadrants.cxx to c1_folder on the cluster. Compile:  
	`g++ volume_10to8_regular_quadrants.cxx -o vor`
7. Submit tasks to cluster using whatever method you prefer
8. After the tasks are finished, process by submitting process.sh (should only need 1-5 CPUs)
	- first need to transfer process_volume_output.m to the cluster
	- End result will be *_vol.txt file for each PDB
	- If the output looks good, you can delete the other 100 files created for each PDB
9. To calculate packing fraction, *_vor.txt has the voronoi volume and *_vol.txt has the actual volume
	- column 1 in *_vol.txt is 1 if the atom is solvent exposed. This can only be used if you ran 100 tasks per PDB

The following files will also be created and can be deleted after the bash script finishes:  
 *ordered.pdb  
 *ordered1.pdb  
 *ordered2.pdb  
 *noH.pdb  

# How does the code work
## Actual volume Calculation
* The protein is placed in a box larger than the protein
* Each atom has a counter for how many points are found in it
* 10^8 random points are generated in this box
* For each point, it is determined if the point is in an atom of the protein
* If the point is in empty space and more than 1.4\AA from the surface of an atom, the closest atom is marked as a surface atom
* If the point is inside one atom, the counter for that atom is increased
* If the point is found inside more than one atom, the ratio of the atomic radii is used to determine which atom to assign the point to. This results in atoms being divided by the plan of intersection of the two atoms

## Voronoi volume calculation
* For each atom, planes of intersection are drawn between that atom and all other atoms in the protein. This plane is drawn proportional to the atomic radii of the atom
* The smallest container around the atom using these planes is drawn, this is the Voronoi cell of this atom
* The volume of this cell is then calculated
* Voronoi volume calculations are performed in vor_size.py 