1. Run [gp_baseline.py](https://github.com/OpenBEL/resource-generator/blob/master/gp_baseline.py) to generate _.belns_ (namespace) and _.beleq_ (equivalence) files, as well as pickled data objects.
    * Check _.belns_ and _.beleq_ files using [ns_check.py](https://github.com/OpenBEL/resource-generator/blob/master/ns_check.py). This should provide some idea of the quality of the equivalence generation, but _pass_ thresholds still need to be determined.
2. Generate _change log_ for namespaces using [change_log.py](https://github.com/OpenBEL/resource-generator/blob/master/change_log.py)
    * Requires pickled data objects from gp_baseline run (1) and the previous release gp_baseline run.
    * Need to determine _pass_ thresholds for numbers of _unresolved_ values per namespace. The more frequent the update, the fewer unresolved values should be found.
3. Generate _.belanno_ (annotation) files using [belanno.py](https://github.com/OpenBEL/resource-generator/blob/master/belanno.py)
4. Run [gene_scaffolding.py](https://github.com/OpenBEL/resource-generator/blob/master/gene_scaffolding.py) to generate gene scaffolding resource document
    * Requires HGNC, MGI, and RGD _.belns_ files from gp_baseline run (1)
    * Output file header points to [testing](http://resource.belframework.org/belframework/testing/) namespaces in header
    * Generate _.xbel_ version from output using BEL Framework Document Converter - File is too large to commit to GitHub!
5. Run [orthology.py](https://github.com/OpenBEL/resource-generator/blob/master/orthology.py) to generate _gene-orthology.bel_ document
    * requires pickeled data objects from gp_baseline run (1)
6. Upgrade [named-complexes.bel](https://github.com/OpenBEL/openbel-framework-resources/blob/latest/resource/named-complexes.bel)
    * use _change_log.json_ (2) and _[bel.rb](https://github.com/OpenBEL/bel.rb) upgrade_ to update existing .bel document to new namespace version

