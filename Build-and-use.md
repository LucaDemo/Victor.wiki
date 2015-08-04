## Build Victor Mobi
Victor Mobi is based on Victor project so you need the respective libraries, especially the Biopool library.

Mobi folder contains three subfolders:
- APPS: contains Mobi main function and compiles in the executable binary
- Sources: contains Mobi classes and functions
- Tests: contains Mobi Tests classes

Each of these folders contains a makefile that builds the classes within. The makefiles are linked to Victor's global makefiles by relative paths so if you want to use them, you must keep Mobi folder in Victor main folder.
First you compile Sources, then APPS; however, this Victor forks provides modified Victor global makefiles so when you build Victor, you automatically build also Mobi Sources and APPS.
The executable binary Mobi can be found in <VICTOR_PATH>/bin folder.

## Run Victor Mobi
Mobi will estimate residues mobility using the provided (mandatory) pdb file as input data, selecting one (and only one) chain per-run. By default output is provided as mobility tracks through console interface, however you can specify an output file for the tracks and also get additional outputs like a new pdb files with models reordered by the closer to the average one (see Victor Mobi Library for details) and mobility "score" for each residue.

### Usage
Mobi -i <inputfile.pdb> [options]

|Option|Value|Description|
|:-----|:---:|:----------|
-i|filename|Input PDB file (mandatory)
-o|filename|Output FASTA file for mobility tracks (default is output on console)
-p|filename|Output PDB file with reordered models (default is no output)
-s|filename|Output text file with residues mobility scores (default is no output)
-c|char|Select chain id (char value), default is the first chain in PDB input
-m|comma separated list|Select models by their id as in PDB input file (comma separated list), default is all models
-t|full path|Specifies binary path for TMscore executable, if not specified searches local path
--d0|numeric|Specifies d0 value for scaled distance, default is 4
--sd|numeric|Specifies threshold for Average Scaled Distance mobility estimation, default is 0.85
--sdd|numeric|Specifies threshold for Scaled Distance Std Deviation mobility estimation, default is 0.09
--psi|numeric|Specifies threshold for Psi angles Std Deviation mobility estimation, default is 20
--phi|numeric|Specifies threshold for Phi angles Std Deviation mobility estimation, default is 20
-v|none|Verbose output
-d|none|Debug output, even more verbose than -v
-h|none|Shows help

###Example #1
Mobility estimation with:
- standard mobi parameters
- mobility output in mobility.fasta
- pdb models reordered in file models.pdb
- all models in the default chain

The command we need is (assuming Mobi binary in current path):

`./Mobi -i 1AB2_input.pdb -o mobility.fasta -p models.pdb`
###Example #2
Mobility estimation with:
- default chain (we know that our PDB has only one chain)
- only odd models (test PDB contains 20 models, id from 1 to 20, so we want models 1,3,5...,19)
- psi and phi angles threshold set to 10 degrees, instead of default 20
- mobility tracks on file mobility.fasta
- residues mobility "score" on file score.txt

The command we need is (assuming Mobi binary in current path):

`./Mobi -i 1AB2_input.pdb -o mobility.fasta -s score.txt --psi 10 --phi 10 -m 1,3,5,7,9,11,13,15,17,19`

##Results detailed
With Victor Mobi we can obtain three distinct output types.
###Mobility Tracks
Mobility tracks show the mobility estimation according to different model data (see [Mobi Methods](http://protein.bio.unipd.it/mobi/help_pages/methods.html) ).
- Average Scale Distance (track #0): mobility is estimated by calculating the average scaled distance between pairs of superimposed (with TMscore) models, all possible model pair are generated during the process. A residue is mobile if the average scaled distance is less than the specified threshold (default is 0.85).
- Scaled Distance Standard Deviation (track #1): mobility is estimated by calculating the standard deviation between the scaled distance of correspondent residues in different models. As for Average Scaled Distance, all possible model pair are superimposed. A residue is mobile if the deviation value is greater than the threshold (default is 0.09).
- Phi Angle (track #2): for each residue the standard deviation of phi angles in all the models is calculated. A residue is mobile if this value is greater than the threshold (default is 20).
- Psi Angle (track #3): for each residue the standard deviation of psi angles in all the models is calculated. A residue is mobile if this value is greater than the threshold (default is 20).
- Secondary Structure (track #4): for each model, the secondary structure is estimated with DSSP algorithm. If a residue has the same secondary structure in all the models, it is non-mobile, otherwise it is mobile. If a residue has only coil or S (see DSSP) structure, then it is marked as coil.
- "All" (track #5): starting from the average scale distance track, filters are applied on the base of all other tracks to obtain the final "all" track. This track is the Mobi mobility track.

A file with all the tracks can be saved specifing -o option, otherwise tracks are shown as console output.

### PDB of ordered models
Victor Mobi can save a PDB file containing all the models ordered from the nearest to the farest from the average. This definition is not clearly explained in Mobi original work, so in Victor Mobi the order is built this way:
- all possible models pair are formed
- superimposition is applied to each pair
- RMSD distance is calculated for each pair
- For each model, the sum of its RMSD is calculated
- The models are ordered from the lower to the higher RMSD sum value

In Pdb output:
- the occupancy column is replaced by the scaled distance deviations for each residue
- the T-factor is replaced by the average scaled distance (x100)

### Mobility Score
This is a text output providing detailed mobility informations. Each line represents a residue, and the columns are, in order:
- the residue number in the chain
- the chain id
- residue short name
- mobile (M) / non-mobile (-) assignment
- Average scaled distance
- Scaled Distance deviation
- Phi angle deviation
- Psi angle deviation
- Index of mobility (square root of the sum of the squared distance of the same residue in all model pairs)

## Notes - Possible bugs
Mobi original procedures are not clear to the author of Victor Mobi, so some algorithm are similar but not the same as the originals:
- The model ordering in PDB file is not the same as in original Mobi, the results are comparable but different.
- Psi and phi angles mobility are not shown in original Mobi output, probably due to an error, however they are provided in Victor Mobi. So Psi, Phi and "all" tracks are different too (94% match for the "all" track with example models).
- Mobility index for score results is also not specified in Mobi original work, but the values obtained in Victor Mobi are close to the original Mobi output.


***
<p align="center">
<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br /><span xmlns:dct="http://purl.org/dc/terms/" property="dct:title">Victor Mobi Wiki</a> by <a xmlns:cc="http://creativecommons.org/ns#" property="cc:attributionName" href="http://protein.bio.unipd.it/victor/index.php/Main_Page">Victor</a> is licensed under a<br><a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.
</p>




