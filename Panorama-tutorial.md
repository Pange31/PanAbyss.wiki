This tutorial explains how to install Panorama and load a test pangenome (Cattle chromosome 6) with annotations.  
It is adapted for Linux systems.

---

## Panorama Installation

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

- For testing, Panorama will be installed in the working directory: `~/work/project/panorama/tuto`.
- In this directory, download the latest Panorama release:
 ```shell 
wget -qO- https://api.github.com/repos/Pange31/Panorama/releases/latest \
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

- Navigate to the working directory (e.g., `~/work/project/panorama/tuto`).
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

<img width="600" height="400" alt="create_db" src="https://github.com/user-attachments/assets/a32cfd0f-4388-46ee-86fa-58d3d8ef6b52" />

## Load annotations

- Once the pangenome has been loaded, select the annotation file "ARS-UCD1.2_chr6.gtf" (A)
- Select the associated genome in the list : ARS_UCD12_0 (B)
- Click on "Load" button (C) and wait for the confirmation message (it will take several minutes, about 2 minutes with an ssd)

<img width="906" height="509" alt="tuto_load_annotations" src="https://github.com/user-attachments/assets/fd8a6eaa-093f-4f9b-abcf-401b69751c12" />


## Region discovery

In this pangenome we know that 4 individuals share a common phenotype (depigmentation in white-headed cattle phenotype), we will try to explore the pangenome to detect shared regions that could be responsible for this phenotype.
* Select the Shared regions discovery tab
* Select the 4 individuals with the phenotype : ARS_UCD12_0, SIM_1_1, SIM_2_1, SIM_3_1 (A)
* Choose the reference haplotype (this is used to define the coordinate in the results) : ARS_UCD12_0 (B)
* Click on the "Find shared regions" button (C)
* Note : we are not using the other parameters because, in this simple example, we are already familiar with the phenotype-individual associations. In cases where the associations are unclear, it is possible to adjust search to be more flexible (allowing non-selected individuals, accepting nodes where not all selected individuals are present, etc.) 

<img width="1285" height="707" alt="tuto_search_regions" src="https://github.com/user-attachments/assets/93042a75-7419-4253-9071-c14e8b6bf173" />

The tools will find 2 regions : 
* The first region has the following properties :
   - This region contains nodes shared exclusively by our four individuals : shared deleted nodes size is 0 (D). 
   - The size of all nodes shared by the 4 individuals is 20546 bp (B). 
   - The region size is 20615 bp (A) : this is slightly larger than the shared size due to the SNPs that are not shared by all four individuals across the region.
   - The region is 
* The second region is a deleted region



