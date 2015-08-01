## Build Victor Mobi
Victor Mobi is based on Victor project so you need the respective libraries, especially the Biopool library.

Mobi folder contains three subfolders:
- APPS: contains Mobi main function and compiles in the executable binary
- Sources: contains Mobi classes and functions
- Tests: contains Mobi Tests classes

Each of these folders contains a makefile that builds the classes within. The makefiles are linked to Victor's global makefiles by relative paths so if you want to use them, you must keep Mobi folder in Victor main folder.
First you compile Sources, then APPS; however, this Victor forks provides modified Victor global makefiles so when you build Victor, you automatically build also Mobi Sources and APPS.
The executable binary Mobi can be found in <VICTOR_PATH>/bin folder.

 


