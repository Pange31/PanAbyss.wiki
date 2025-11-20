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
  wget https://ftp.ensembl.org/pub/release-110/gff3/bos_taurus/Bos_taurus.ARS-UCD1.2.110.gff3.gz 
  ```
- Decompress the annotation file:
  ```shell 
  gzip -d Bos_taurus.ARS-UCD1.2.110.gff3.gz 
  ```
- Keep only chromosome 6 annotations:
  ```shell 
  grep -P "^6\t" Bos_taurus.ARS-UCD1.2.110.gff3 > ARS-UCD1.2_chr6.gff3 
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

- Once the pangenome has been loaded, select the annotation file "ARS-UCD1.2_chr6.gff3" (A)
- Select the associated genome in the list : ARS_UCD12_0 (B)
- Click on "Load" button (C) and wait for the confirmation message (it will take several minutes, about 2 minutes with an ssd)


