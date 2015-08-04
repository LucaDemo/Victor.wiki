## Structures
### Proteins and models
In Victor Mobi proteins are represented by MobiProtein class. MobiProtein publicly extends Victor Protein class adding new functionalities for an easier model loading and interaction with other Victor Mobi classes.
As for Protein class, a MobiProtein can be loaded from a pdb file:
```C++
PdbLoader pl(inFile);
MobiProtein* prot = new MobiProtein();
pl.setChain(chainID);
prot->load(pl);
```
These instructions will load all the models related to the selected chain in the input Pdb file with a single load call.
With MobiProtein you can decide to load a subset of all the models, you can specify which models to load by passing a unsigned int vector to load function:
```C++
vector<unsigned int> models = vector<unsigned int>();
models.push_back(1);
models.push_back(4);
models.push_back(8);
prot->load(pl,models); //will load models with ID 1, 4 and 8
```
After the models have been loaded, you can access to them by using the getModel method of MobiProtein. As for Protein class, models are instances of Spacer class. Original model ID (as in pdb file) is not the same in the protein object. However the relations are tracked by MobiProtein.
```C++
vector<unsigned int> models = vector<unsigned int>();
models.push_back(1);
models.push_back(4);
models.push_back(8);
prot->load(pl,models); //will load models with ID 1, 4 and 8
Spacer* m;
m = prot.getModel(1);  //will retrieve model of index 1 in the protein, that is model 4 in Pdb
m = prot.getModel(4);  //error, index 4 is out of bound, we have 3 models
m = prot.getModelByPdbID(8); //will retrieve model with ID 8 in Pdb input, that is model with index 2
```
### VectorCollection
VectorCollection is a structure used to easily manage large number of numeric vectors. All vectors inside the collection must have the same size (sizes are checked and runtime error are raised).
The most important functions provided by this class are per-index mean,standard deviation and a mobility index.
Internally each vector is identified by an integer id, directly assignable or automatically assigned given two other integer IDs in such a way that an ordered pair of IDs produce one and only one ID. This is useful since we often memorize distance vectors between model pairs and then we want to get all the vectors related to a given model.
```C++
VectorCollection<V> collection;
//v1, v2, v3 are vector<V> of same size; m1, m2, m3 are model ids (int)
collection.addValue(m1, m2, v1); //v1 id is assigned using m1 and m2 values
collection.addValue(m2, m3, v2);
collection.size(); //returns 3
collection.vectorsSize(); //returns v1.size(), that is equal to v2.size()
collection.getModels(); //returns a vector<int> [m1,m2,m3]
collection.getValuesByModel(m1); //returns a VectorCollection<V> containing only v1
collection.getValuesByModel(m2); //returns a VectorCollection<V> containing v1 and v2
collection.getValuesByModel(m3); //returns a VectorCollection<V> containing only v2
```
### MobiMethods
MobiMethods is the core class of Victor Mobi. When instantiated it containts Mobi parameters; you can then run Mobi calculation on a MobiProtein object so that MobiMethods object populates with tracks, distances, scaled distances and angles VectorCollections. The main Mobi functions are defined in this class.
```C++ 
PdbLoader pl(inFile);
MobiProtein* prot = new MobiProtein();
pl.setChain(chainID);
prot->load(pl);
// TMscore: here we use an external binary
TMScoreBin* tm = new TMScoreBin(tmbin,".");
//create MobiMethods object with specified parameters
MobiMethods mobility(d0, CA, sd_th, sdsd_th, psi_th, phi_th);
//mobility object contains only Mobi parameters, no tracks or other data
mobility.isDone();  //return value "false" cause mobility has not been performed
//mobility calculation ("all" track is returned) and MobiMethods object is populated
vector<int> mobilityTrack = mobility.mobiMobility(prot,tm);
mobility.isDone();  //now it returns "true"
//we want all the scaled distances
VectorCollection<double> scDist = mobility.getScaledDistances();
//we could now calculate the average scaled distance values and compare to threshold building track#0...
vector<double> scDistVals = scDist.mean();
//...but we already have that track. Just get it:
vector<int> track0 = mobility.getSDMeanMobility();
```

MobiMethods provides (as static) all the functions used in the mobility calculation (like functions to populate VectorCollections of distances or angles).

Example: we want only the Psi angles track (is a fast operation), but not the others that would require much more time (cause of models pairing and superimpositions):
```
VectorCollection<double> psiAngles;
MobiMethods::psis(prot,psiAngles);
//get psi angles standard deviation per residue
vector<double> psiDevs = psiAngles.stdDev();
//psi angles track with threshold 20°
vector<int> psiTrack;
for (unsigned int i = 0; i < psiDevs.size(); i++)
   psiTrack.push_back(psiDevs > 20 ? 1 : 0);
```

## Utilities and others
### TMScoreBinder
TMScoreBinder is a "binding" class that provides TMscore superimposition functionality.
Victor Mobi allows the user to use an external TMscore binary, it is however required that the binary usage and output is compliant to [official TMscore](http://zhanglab.ccmb.med.umich.edu/TM-score/) program.
You can provide your own classes and algorithm, in this case you need a Proxy object that extends TMScoreBinder class overriding all the virtual methods inside (keeping exactly the same method signature). Description of what each method is expected to do is provided in class documentation.

### MobiUtils
This class provides general utility function such as:
- formatted file output (score, pdb and tracks output)
- sorting functions

For usage examples, just have a look at [Mobi main function](https://github.com/LucaDemo/Victor/blob/master/Mobi/APPS/Mobi.cc).
***
<p align="center">
<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br /><span xmlns:dct="http://purl.org/dc/terms/" property="dct:title">Victor Mobi Wiki</a> by <a xmlns:cc="http://creativecommons.org/ns#" property="cc:attributionName" href="http://protein.bio.unipd.it/victor/index.php/Main_Page">Victor</a> is licensed under a<br><a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.
</p>