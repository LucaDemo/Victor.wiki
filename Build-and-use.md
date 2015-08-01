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
-o|filename|Output FASTA file for mobility tracks
-p|filename|Output PDB file with reordered models
-s|filename|Output text file with residues mobility scores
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
Mobility tracks show the mobility estimation according to different model data.
- Average Scale Distance (track #0): mobility is estimated by calculating the average scaled distance (see [Mobi Methods](http://protein.bio.unipd.it/mobi/help_pages/methods.html) ) 




