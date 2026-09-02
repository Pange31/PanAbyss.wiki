# PanAbyss

PanAbyss is a tool designed to explore and visualize pangenome.

To do that it modelizes the pangenome into a neo4j database and uses a set of Python functions that allow processing of this database. This enables searching for regions of interest, querying pangenome regions by genomic coordinates or annotation, computing proximity trees between individuals, retrieving the sequences of a visualized region, and more.

The following section describe the different functionalities:

* [Database management](#database-management)
* [Shared region discovery](#shared-region-discovery)
* [Visualization](#visualization)
* [Phylogeny tools](#phylogeny-tools)
* [Sequences](#sequences)


--- 

## Database management

Database management contains all functionalities to create database, it includes graph creation, annotations loading, and other operations to administrate the database : reset, generate import file, dumping, etc.

The global process of database creation is the following:
1. Creation of the database from gfa files. This creation launch the following steps:
* Conversion of gfa files into neo4j csv files.
* Create the database using neo4j import procedure using: neo4j.dump file if present in *data/import* directory, else *data/import/*.csv* files in the *data/import* directory, else create an empty database.
* Create the neo4j docker container using the name set.
* Create the stats and the indexes. 
2. Creation of annotation from gff / gtf files. This creation works in 2 steps:
* Create annotations nodes into database.
* Link the annotations to the pangenome's nodes.


### GFA loading

<img width="1545" height="884" alt="create_db" src="https://github.com/user-attachments/assets/531a29f8-56b8-4697-8a1d-ec03d5636b20" />

This part allows to load gfa files and to create the database. If it is possible to load gfa files after database creation it is not recommended for big gfa files.

* **A**: name of the docker neo4j container. This name should be set to understand the data loaded in the database, for example : cattle_24haplotypes_pggb. This name is permanent unless the database is deleted (see reset).
* **B**: Neo4j image. This is a list of neo4j images compatible with the tool.
* **C**: this dropdown allows to load directly a gfa file into the **/data/gfa** directory. It is only for small gfa files, otherwise it is required to put the gfa files directly into **/data/gfa** directory.
* **D**: List of gfa files into **/data/gfa** directory. If the list is not up to date refresh the page. The select all the gfa files to load.
* **E**: chromosome associated to the file. It is important to understand this input. The are 3 possibilities when loading gfa files:
  - A unique GFA file with no chromosome: in this case it is required to set a chromosome value to zero.
  - A unique GFA file with multiple chromosomes: in this case the chromosome is defined in the P or W lines and the is no value to set in this input. For P lines, the format must follow one of the two format below:
    - ```genome#haplotype#chromosome```
    - ```genome.haplotype.chromosome```
  - One file per chromosome: in this case it is possible to use the chromosome defined in the P / W lines (in this case let the value of the input empty) but it is recommended to set the value directly in the input associated to each gfa file to avoid problem of P lines format typically.
* **E**: Once GFA files are selected and chromosomes are defined for each file, click on the "Create new DB" button.
* **F**: After clicking on *F* a confirmation is asked because the process will delete all existing data. Click on the button to continue.
* **H**: The spinner will remain displayed until the operation is complete. If the tool has been launched with the *launch.sh* script and if the graph is huge, the server will probably loose connection and an error will be displayed but the process of database creation won't be stopped, watch the log files or console log to see when the process is terminated.
* **E**: After database creation, the E button will be modified into *Load GFA* button. This allows to load GFA after the creation of the database but it is not recommended for big GFA files because this procedure is far slower than the GFA files importation in the creation procedure.

### Annotations loading

<img width="1049" height="622" alt="load_annotations" src="https://github.com/user-attachments/assets/f5aa74be-7f8f-442d-82e4-f01b1fd0d3f0" />

This part allows to load gtf / gff files into the database. The load button will be clickable only once the database will be fully created.

* **A**: this dropdown allows to load directly a gff/gtf file into the **/data/annotations** directory. It is only for small files, otherwise it is required to put the files directly into **/data/annotations** directory.
* **B**:  annotations file (gff or gtf files) present in *data/annotations* directory (may require a page refresh if a file is not present). Select the annotations you wan't to load. An annotation can be load at any time.
* **C**: haplotype associated to the annotation file. It is required to select a reference for each annotation file, this haplotype will be used to link the annotation to the pangenome's node thank's to the defined haplotype coordinates.
* **D**: Load button to launch the creation of annotation into database. For big annotation files it may require several minutes. This button is available only if database has been created.

### Database management

<img width="1095" height="657" alt="DB_management" src="https://github.com/user-attachments/assets/9587fb32-dde7-4951-b19c-23a8a90173b3" />

This section allows some specific operations on database:
* **A**: reset all database. This operation completely reset the project and the data.
* **B**: delete all annotations into database. The pangenome data are preserved.
* **C**: this allow to generate the neo4j csv import files. This can be used to regenerate csv files into *data/import* directory and to use them to create another database (generation of csv files is a long step in database creation for big gfa files). These csv files can be used in another *data/import* directory of another project.
* **D**: create all indexes in the database. Normally this step is done when creating a database but if the database has been successfully created but not the indexes it is possible to recreate it.
* **E**: create stats. Normally this step is done when creating a database but if the database has been successfully created but not the stats it is possible to recreate it.
* **F**: Dump db. This will generate a neo4j.dump file into *data/import* directory. As for the csv files, this file can be used to recreate a new database by putting it into the *data/import/ directory of a new project. Advantage of this import procedure: it is faster because it recreate the whole database (including indexes). But neo4j uses the size of the dump file in memory so it is not made for big database (in this case it is required to use the csv files).

--- 

## Shared region discovery

This page allow to explore the pangenome to find region of interest. This search will look for nodes shared by selected individuals (specifics nodes or specific deletions). Because many nodes can be detected and because they are often located in nearby regions, regions are then constructed by grouping nearby nodes (size set by the user). For large pangenomes computation can take hours (for human or cattle pangenomes with about 30 haplotypes it takes about 1 to 10 minutes), but once the calculation is complete the result is stored in a database so it can be retrieved immediately later on (this is handle automatically; when the same parameters are selected, the algorithm first checks the database to check if the result already exists). The result storage is limitated by the max_gwas_store.

### Search parameters

<img width="1068" height="700" alt="search_regions_parameters" src="https://github.com/user-attachments/assets/a7b50506-788a-416d-83cf-407ce90f20b4" />


Here is a description of the different parameters:

* **A**: Select the individuals for which you want to search shared regions. In this example we select 4 individuals that share a common phenotype and ignored (red cross) *BV_2_1* and *BV_3_1* individuals, this means that these 2 individuals can be present with the selected or not (the algorithm ignore them).
* **B**: Minimal size of the node to detect. If a node is beyond this value it won't be detected.
* **C**: Maximal size of the node to detect. This value is set only if it is desirable to detect SNP, in this case set 0 in A and 10 (for example) in B. The structural variations won't be detected but it will get all the small variations.
* **D**: minimal percentage of selected haplotypes that must be present on a node to detect it. For example, if 10 haplotypes are selected, if this value is set to 90% then nodes with 9 or 10 on the 10 selected haplotypes will be detected. Is set to 100% then a node id detected only if all selected haplotypes are present.
* **E**: tolerance perecentage. If set to 0% then a node will be detected only if only selected haplotypes are present on this node. If set to 10% and if 10 haplotypes have been selected, then a node with the selected haplotypes and maximum one non-selected haplotype will be detected.
* **F**: maximum gap between 2 detected nodes to group them into the same region.
* **K** : Use the cache is selected (immediate results if the query has already been treated), else this will launch the computation even if it has already been treated.
* **G**: if the search for deletion has been checked, then the algorithm will check for nodes where all non-selected haplotypes are present but no one of the selected haplotypes. The *G* value allows to detect nodes with only a portion of the non-selected haplotypes. By setting it to 90% then nodes with 90% of non-selected haplotypes but noone of the selected haplotypes will be detected. Be careful, low values for this parameter result in much longer durations and little biological meaning.
* **H**: limit the search to a unique chromosome.
* **I**: reference haplotype to define coordinates and annotations in the results.
* **J**: launch the computation.

### Search results


<img width="1068" height="906" alt="search_results" src="https://github.com/user-attachments/assets/f6f00617-cf7c-4ed3-8a81-c5d5b431be8d" />




The result table shows the different found region and display there coordinates with the selected haplotype. 3 columns display annotations before, within and after the region. The size columns indicate *region size* (end of the region - start of the region), *shared size* (cumulated size oh detected nodes within the region) and *deleted nodes size*. This last size is computed as the median size of all paths found into the deleted region.

This results offers the following functionalities:
* **Switch**: allows to display manhattan plot instead of nodes size plot.
* **Filt1**: Filter the higher p-value size plot or lower nodes size in manhattan plot. If set to 1, only the 1%of the higher / smaller value will be displayed. If set to 100% all the detected nodes will be displayed.
* **Exp1**: export the results into a csv file.
* **Exp2** : same functionality but with the sequences of each region.
* **Load** : load a csv with regions. First select the csv file and then click on this button to load it. This is usefull to reload a result and to avoir computation time, but the graph won't be displayed.
* **Sel**: by selecting a region in the first column, PanAbyss will display it.
* **Filt2**: user can define filter operations, for example "> 10" in score column will filter all the results where score is lower than 10.
* **Seq**: by clicking on this column the sequence will be displayed.
* **Graph**: display the shared / detected nodes with y-axis = size of the node or -log10(p-value), x-axis mean position of the node (i.e. average of all haplotypes position existing on the node).



--- 

## Visualization


<img width="1207" height="902" alt="display" src="https://github.com/user-attachments/assets/97f0e123-60b7-4909-a8a2-ab2422a0686a" />




The display screen offers numerous options for customizing the display:
* **Hap**: reference haplotype to define coordinates.
* **Chr**: chromosome on which the coordinates are defined.
* **Sear1**: search a region by coordinates on the reference haplotype / chromosome.
* **Sear2**: search a region by annotation (the feature is selected in the dropdown and the name is set in the input box) on the reference haplotype / chromosome.
* **Sear3**: click to sarch and display the region.
* **Reg**: information about the current displayed region.
* **H**: list of haplotypes. Unselect the haplotypes you don't want to visualize: nodes containing only these haplotypes won't be displayed.
* **H1**: save the displayed graph in png. The graph are saved in *export/graphs* directory or downloaded in server mode.
* **H2**: save the displayed graph in jpg. The graph are saved in *export/graphs* directory or downloaded in server mode.
* **H3**: save the displayed graph in svg. The graph is downloaded in local or server mode.
* **Z1**: select before a sub-region of the graph by clicking on *shift* key and then select nodes with the mouse. Then click on this button to zoom on the selected region.
* **Z2**: reset zoom. Returns to the first region before zooming.
* **Z3**: zoom out 2000 bp. This will loop for the region 1000 bp before and 1000 bp after the current displayed region.
* **Leg**: display the legend.
* **Viz**: graph description:
    - Node shape : a node is drawn as a round rectangle, unless if it's a repeated node in which case it will be displayed as an ellipse.
    - Node color : The color of the nodes ranges from blue to red. The bluer the color, the less common the node (node associated with only one or a small number of haplotypes). Conversely, red nodes are those of the core genome shared by all haplotypes.
    - Node size : the size of a node is proportionnal to the size of the sequence associated.
    - Link size : the size of a link is proportional to the number of haplotypes passing through that link.
    - Link shape : the dashed links represent structural variations for which nodes are likely missing for the associated individuals.
    - Link direction : The direction is defined as follows: if the reference individual traverses the link, their direction is used; otherwise, the direction most commonly observed among the individuals passing through the link is chosen. For color-coded individuals, the specific direction for each is indicated by their assigned color. 
* **P1**: set the minimal node's size to display. By setting to 10 for example, it allows to filter the SNP and to make the graph easier to visualize.
* **Alg**: set the layout (default is *fcose*). The *Dagre* layout will provide a linear visualization of the data, which is often less aesthetically pleasing but easier to read in some cases. The *Preset* layout computes coordinates based on the mean position, it allows to display more nodes than other layout.
* **Comp1**: if selected this will compact the nodes for which there is only one successor and only one predecessor (this is usefull only if min node size is set > 1). This allow to simplify graph visualization. The information will be aggregated on the compacted node but not the sequence which will be the sequence of the first node. 
* **Comp2**: set the minimal flow to compact nodes. For example, if set to 50% then this will not compact nodes with flow < 50%. This can be usefull to compact only core pangenome nodes and to keep the diversity displayed. Another way to compact nodes is to select them and to click on "update graph" button: only the selected nodes will be compacted (useful to simplify region of the graph).
* **P2**: set the edges size for colored haplotypes (see **Col**). This is usefull to identify an haplotype or a group of haplotypes.
* **P3**: node size scale, set it to the minimum value to see the overall shape of the region, or increase it to make the nodes larger.
* **P4**: hide annotations. Usefull when too many annotations are displayed.
* **P5**: nodes name. If selected then all nodes name will be displayed.
* **P6**: show exons. It will color nodes associated to an exon annotation with the selected color.
* **S**: options selector. When not selected, the color picker view is activate, else the shared path is activated.
* **col**: color picker option. It allows to define one color per haplotype.
* **Up**: after setting an option, click on this button to refresh the graph. 
* **Inf**: information about the selected node / edge. To select a node / edge just click on it, to unselect it is required to click on an empty region.
* **Genes**: user can pick a color to color the corresponding gene annotation. In this case, only the colored genes annotations will be displayed.

When *shared path* is selected the option display switch to the *shared path* visualization:

<img width="840" height="238" alt="shared_path" src="https://github.com/user-attachments/assets/381452da-73be-4b76-8e78-f09df4a9f3b7" />


* **V**: select the haplotypes for which you want to display shared paths.
* **W**: select the minimum percentage of selected haplotypes to be present on a node to color path. If set to 100% then only path between nodes where all the selected haplotypes are present will be colored. If set to 0% then path between nodes containing minimum one of the selected haplotype will be displayed.
* **X**: select the percentage of non-selected haplotypes that can be present between 2 nodes to color the path. Is set to 0% then links between nodes containing one or more non-selected haplotype won't be colored. If set to 10% with 10 non-selected haplotype then link with maximum one of non-selected haplotype will be colored.
* **Y**: color used to color shared path.

Example: if *W = 50%* and *X = 10%" with 10 selected haplotypes and 10 non selected haplotypes, then links with at least 5 of the selected haplotypes and maximum 1 of the non-selected haplotype will be colored.

--- 

## Phylogeny tools

The phylogeny tools allows to compute and visualize proximity trees: a global tree (on the whole pangenome) and a local tree (on the visualized region).

* The global tree is computed by a random sampling of the whole graph. The selected nodes are then used to construct a matrix of absence / presence (PAV-matrix) of the node for each individual. Then a tree can be compute from this matrix by 2 methods:
  - Neighbor joining: a fast method adapted to big pangenomes, but less accurate. A distance matrix is computed from the PAV-matrix (hamming distance) and the neighbor joining algorithm is applied on it to computes the tree.
  - RaxML-NG method: use the RaxMl-NG method on the PAV-matrix. This method give better results but is slow for big pangenome's graphs (when there is many haplotypes and if the pangenome is large it is not recommended to use this algorithm because it will be too slow).

* The local tree are computed on the nodes currently displayed. A distance matrix is computed by applying a Jaccard index on the nodes (by taking into account the direction traversal of the nodes (direct / reverse). The neighbor joining algorithm is applied on this matrix to computes the tree.


<img width="1052" height="874" alt="phylo" src="https://github.com/user-attachments/assets/b41e480d-e202-46be-9361-ad8eca9b4138" />



* **A**: if a reference tree exists (newick format) for this specie it is possible to load it to display it.
* **B**: compute the global tree.
* **C**: select the method to compute the tree.
* **D**: limit the tree to a unique chromosome.
* **E**: load the last computed global tree.
* **E2**: export the tree in newick format in *export/phyl* directory or download it in server mode..
* **F**: global tree display.
* **G**: compute the local tree.
* **H**: save the local tree in *export/phyl* directory or download it in server mode.
* **H2**: use the size of nodes as weights to compute the local tree.
* **I**: local tree display.


--- 

## Sequences

This page allows to get the sequences for each individual in the displayed region.

<img width="1066" height="641" alt="sequences" src="https://github.com/user-attachments/assets/229346b6-98a0-4680-8c80-eb2134099e50" />


* **Seq**: get the sequences for the current displayed region.
* **Fasta**: get the sequences for the current displayed region in a fasta file.


