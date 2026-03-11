This tutorial explains how to install PanAbyss and load a test pangenome (Cattle chromosome 6) with annotations.  
It is adapted for Linux systems.

---

## PanAbyss Installation

### Check Prerequisites

Ensure the following before starting:

- Minimum 20 GB of RAM.
- Docker is installed and your user can run it:
  ```shell
  docker run hello-world
  ```
  If the container runs correctly, you can proceed. Otherwise, follow the Docker installation procedure for your OS.
- Conda is installed:
  
  ```shell 
  conda --version
  ```
  If the command is not found, install Conda according to your OS instructions.
- Available disk space of approximately 1 GB (SSD highly recommended).

---

### Get the Tool

- For testing, PanAbyss will be installed in the working directory: `~/work/project/PanAbyss/tuto`.
- In this directory, download the latest PanAbyss release:
 ```shell 
wget -qO- https://api.github.com/repos/Pange31/PanAbyss/releases/latest \
  | grep "browser_download_url" \
  | grep -i ".zip" \
  | cut -d '"' -f 4 \
  | xargs wget -O latest.zip
 ```
- Unzip the downloaded file:
   ```shell 
  unzip latest.zip
  ```
- Make the launch script executable:
  ```shell
  chmod +x launch.sh
  ```

---

## Retrieve Data

- Navigate to the working directory (e.g., `~/work/project/PanAbyss/tuto`).
- Go to the GFA data directory:
  ```shell 
  cd data/gfa 
  ```
- Download the chromosome 6 pangenome:
  ```shell 
  wget https://zenodo.org/records/15097551/files/6.pggb.gfa.gz 
  ```
- Decompress the file:
  ```shell 
  gzip -d 6.pggb.gfa.gz 
  ```
- Move to the annotations directory:
  ```shell 
  cd ../annotations 
  ```
- Download the annotation file:
  ```shell 
  wget https://ftp.ensembl.org/pub/release-110/gtf/bos_taurus/Bos_taurus.ARS-UCD1.2.110.gtf.gz
  ```
- Decompress the annotation file:
  ```shell 
  gzip -d Bos_taurus.ARS-UCD1.2.110.gtf.gz 
  ```
- Keep only chromosome 6 annotations:
  ```shell 
  grep -P "^6\t" Bos_taurus.ARS-UCD1.2.110.gtf > ARS-UCD1.2_chr6.gtf 
  ```

---

## Load pangenome

- Return to the working directory:
  ```shell 
  cd ../.. 
  ```
- Launch the application:
  ```shell 
  ./launch.sh 
  ```
  This will install dependencies and may take a few minutes.
- Once the dependencies are installed and the application is running, open your browser at: [http://localhost:8050/](http://localhost:8050/)
- Go to the "DB management" page and enter the following information:
  - Docker container name: choose a name, e.g., `tuto_cattle_chr6` (A)
  - Select the GFA file `6.pggb.gfa` (B) and enter `6` in the corresponding input field (C)
  - Click the "Create new DB" button (D) and then on the confirmation button (E). Then wait for the confirmation message (this may take several minutes, about 5 to 10 minutes with an ssd and according to your ressources).
- **Important note**: the input field (C) allow to define the chromosome associated to a file. If there is a unique gfa file containing multiple chromosomes then this value must not be set (PanAbyss will use the chromosome value defined in P / W lines). In other case it is strongly recommended to set it: 
  - If there is no chromosome: set this value to zero (compulsory, else the database won't be correctly constructed).
  - In other case (one gfa file per chromosome): set the chromosome value associated to each file (even if there is a unique file). It is possible to let the value empty, in this case PanAbyss will use the value defined in P / W lines, but it is recommended to set it because the gfa format is not always well followed.

<img width="1147" height="851" alt="tuto_create_db" src="https://github.com/user-attachments/assets/6f3e580f-2af0-4c44-8767-935ddd7aa40f" />


---

## Load annotations

- Once the pangenome has been loaded, select the annotation file *ARS-UCD1.2_chr6.gtf* (A)
- Select the associated genome in the list: *ARS_UCD12_0*(B)
- Click on "Load" button (C) and wait for the confirmation message (it will take several minutes, about 2 minutes with an ssd)

<img width="906" height="509" alt="tuto_annotations" src="https://github.com/user-attachments/assets/bc75137a-819c-4e1b-a4fd-4c648e179da0" />


---

## Region discovery

In this pangenome we know that 4 individuals share a common phenotype (depigmentation in white-headed cattle phenotype), we will try to explore the pangenome to detect shared regions that could be responsible for this phenotype.
* Select the Shared regions discovery tab
* Select the 4 individuals with the phenotype: *ARS_UCD12_0*, *SIM_1_1*, *SIM_2_1*, *SIM_3_1* (A)
* Choose the reference haplotype (this is used to define the coordinate in the results): *ARS_UCD12_0* (B)
* Click on the "Find shared regions" button (C)
* Note: we are not using the other parameters because, in this simple example, we are already familiar with the phenotype-individual associations. In cases where the associations are unclear, it is possible to adjust search to be more flexible (allowing non-selected individuals, accepting nodes where not all selected individuals are present, etc.) 

<img width="1285" height="707" alt="tuto_search_regions" src="https://github.com/user-attachments/assets/93042a75-7419-4253-9071-c14e8b6bf173" />

The tools will find 2 regions:
* The first region has the following properties:
   - The region start on chromosome 6 at the 70,099,514 position and end at the 70,118,570 position. These position are defined on the *ARS_UCD12_0* individual
   - This region contains nodes shared exclusively by our four individuals: shared deleted nodes size is 0 (D). 
   - The size of all nodes shared by the 4 individuals is 20,546 bp (B). 
   - The region size is 20615 bp (A): this is slightly larger than the shared size due to the SNPs that are not shared by all four individuals across the region.
   - The region is 46,563 bp upstream of the *KIT* gene and 144,898 bp downstream of the *U6* gene.
   - There is no annotation within the region.
* The second region is a deleted region because there is no *shared size* value and only *shared deleted nodes size* value.
* The graph (G) shows where the shared or deleted nodes have been found and their size. The x-axis shows the mean position of the node.
* By clicking on the *Get sequence* button (F) that will display the sequence of the region.

<img width="1341" height="877" alt="results_search" src="https://github.com/user-attachments/assets/fb20daa3-31bb-49b6-b334-5dda4fa7c6e1" />


---

## Region display

* We want to visualize the first region: select this region in the first column (E), this will go directly to the home page and display the selected region.
* To get a little larger region click on the *zoom out 2000 bp* (A): this will displayed the core pangenome before and after the region.
* Description of graph elements:
   - The nodes are colored from blue (pangenome-specific nodes) to red (core genome nodes).
   - Square nodes are repeated nodes.
   - The edge direction is fixed by the selected *Reference haplotype* and if this haplotype is not present on node then it is determined by the majority of individuals passing through this node.
   - Dashed edge means that the two nodes are distant for at least one individual and that there are missing nodes between these two nodes for these individuals.
* By clicking on a node or an edge it display the information associated.
* Let's color the shared path between our four individuals, there is two options:
   - Color to each individual: select a specific color four each of the four individual and click on *Update graph* button.
   - Or color the shared path: select *Search shared paths* (B), this will displayed another selected panel. Select the four individuals  and click on *Update graph* button.
* SNP visualization: by default the nodes minimum size if set to 10 bp, reduce it to zéro to display all nodes (C). The display will be less clear but will allow all the variations in the region to be visualized.

<img width="1917" height="871" alt="display_region" src="https://github.com/user-attachments/assets/a88c1b26-09da-452c-9526-aa86549e6d72" />

---

## Computing proximity trees

* Select the *Phylogenetic* tab
* Compute the local tree: this will generate a tree for the region visualized. Just click on the *Plot tree of the selected region* button (A). It is possible to save it by clicking on the "Save tree" (B) => the tree will be save into the *export/phylo/tree.nwk* file (in the working directory). We can check that our four individuals are very close.
* Compute the tree on the whole pangenome: click on the ** button (C).

<img width="1922" height="876" alt="tuto_phylo" src="https://github.com/user-attachments/assets/5916666f-9e52-478a-acda-b40edca74c16" />


---

## Computes the sequences

To get the sequences of each individuals in the vbisualized region, follow these step:
* Select the *Sequences* tab
* Click on the *button (A)*: it will display a table with sequences associated to each individuals for the current visualized region.


<img width="1917" height="822" alt="tuto_sequences" src="https://github.com/user-attachments/assets/7efaf824-f5fc-4604-a723-cc3eb7b53c14" />






