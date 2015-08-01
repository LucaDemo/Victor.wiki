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
|-i|filename|Input PDB file (mandatory)|

- -i <filename> Input PDB file (mandatory)
- -o <filename>&#09;&#09; Output FASTA file for mobility tracks
- -p <filename>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Output PDB file with reordered models
- -s <filename>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Output text file with residues mobility scores
- -c <id>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Select chain id (char value), default is the first chain in PDB input
- -m <models> &nbsp;&nbsp;&nbsp;&nbsp;Select models by their id as in PDB input file (comma separated list), default is all models
- -t <path>\tSpecifies binary path for TMscore executable, if not specified searches local path
- --d0 <number>\tSpecifies d0 value for scaled distance, default is 4
- --sd <number>\tSpecifies threshold for Average Scaled Distance mobility estimation, default is 0.85
- --sdd <number>\tSpecifies threshold for Scaled Distance Std Deviation mobility estimation, default is 0.09
- --psi <number>\tSpecifies threshold for Psi angles Std Deviation mobility estimation, default is 20
- --phi <number>\tSpecifies threshold for Phi angles Std Deviation mobility estimation, default is 20
- -v\t\tVerbose output
- -d\t\tDebug output, even more verbose than -v
- -h\t\tShows help


