Welcome to the vOMIX-MEGA wiki!
# Quick Start
vOMIX-MEGA is here to simplify everything, remove tedious ad-hoc coding, simplify and speed up viral metagenomic analysis by miles, all while maintaining full freedom to tune parameters to your liking. To have a quick start on your analysis, you need to: 

1. **Install vOMIX-MEGA**
2. **Configure a `sample_list.csv` file**

> NOTE: The `sample_list.csv` takes SRA accessions and automatically downloads and processes the data for you.

> NOTE: vOMIX-MEGA has been designed to use a maximum of 24Gb of memory regardless of the size of data and number of threads used. That's what makes vOMIX-MEGA awesome. You can further reduce this number by introducing the `--config splits=8` which will reduce memory use at the expense of computation time. More on that later.

***

## 1. Install vOMIX-MEGA

> NOTE: Before installation, please make sure that your conda is up to date for snakemake compatibility.

_1.1 Install the vOMIX-MEGA Base Environment:_

```bash
# Make sure conda is updated for snakemake compatibility [IMPORTANT]
# Set channel priority to strict before running vOMIX-MEGA to ensure reproducibility [IMPORTANT]
conda config --add channels bioconda
conda config --add channels conda-forge
conda config --set channel_priority strict

# Install Base Environment
conda create -n vomix -c conda-forge snakemake=8.25.5 biopython=1.84 -y # does not include cluster execution plugs. See more at https://snakemake.github.io/snakemake-plugin-catalog/index.html
conda activate vomix # activates the vomix enviroment

# Verification
snakemake -v # shows the current snakemake version
conda info -envs # the vomix environment should be shown to be active
```

_1.2 Download the GitHub Repository and Install vOMIX-MEGA

```bash
# clone from GitHub
git clone https://github.com/holab-hku/vOMIX-MEGA
cd vOMIX-MEGA
pip install .
```

_1.3 Test Viral Contig Identification using Sample Data_

> NOTE: The Vomix CLI uses the format `vomix <module> <options>` to run. Please see https://github.com/holab-hku/vOMIX-MEGA/wiki/Run-&-Configuration for more information

```bash
# Use more memory (22 GB) but run faster (~10 mins)
vomix viral-identify --outdir test_res --fasta sample/contigs/contigs_simulated_viral_nonviral.fasta --splits 0 -j 4 --latency-wait 20 

# Use less memory (8 GB) but run slower (~40 mins)
vomix viral-identify --outdir test_res --fasta sample/contigs/contigs_simulated_viral_nonviral.fasta --splits 8 -j 4 --latency-wait 20                       
```

_Options:_
```
--latency-wait
    Wait-time to check for files when they are created. Min 20 seconds for CheckV-PyHMMER

--max-cores 
   Use at most N CPU cores/jobs in parallel. If N is omitted or 'all', the limit is set to the number of available CPU cores. In the case of cluster/cloud execution, this argument sets the maximum number of cores requested from the cluster or cloud

--fasta
   Single-sample fasta input for analysis. Available only in certain modules. Read more in our docs. 

--outdir
   Select the output directory for hierarchal results formatting || default: "./results"
    
--splits
   Splits data into N chunks to reduce memory usage wherever possible || default: 0
```

> NOTE: To see all vomix parameters run `vomix -h` or `vomix -help`. 

Additional configuration related to Snakemake can be defined as shown in this page: https://github.com/holab-hku/vOMIX-MEGA/wiki/Run-Options

Please read more in our [Run & Configuration](https://github.com/holab-hku/vOMIX-MEGA/wiki/Run-&-Configuration) documentation page. 

***


## 2. Configure a `sample_list.csv` file

```tsv 
sample_id       accession       assembly        R1      R2
        SRR5898936
        SRR5898937
        SRR5898934
```
The sample_list.csv is a comma-delimited table noting sample names and their assemblies, and pointing to the location of the paired-end sequencing files if available. The easiest way to run vOMIX-MEGA is by writing NCBI SRA accession names as noted above. For the full tutorial, please visit our [Advanced Usage](https://github.com/holab-hku/vOMIX-MEGA/wiki/Advanced-Usage#-sample-list-tsv) documentation page. 

***

## 3. Start your end-to-end viral metagenomic analysis!

```bash
# Dry run to check which analysis steps will be performed
vomix end-to-end --outdir sample/results --datadir sample/fastq --samplelist sample/sample_list.csv -n -j 4

# Run your pipeline (Run without dry run enabled)
vomix end-to-end --decontam-host False --outdir sample/results --datadir sample/fastq --samplelist sample/sample_list.csv -j 4
```

_Options:_
```
--latency-wait <int>
    Wait-time to check for files when they are created. Min 20 seconds for CheckV-PyHMMER

--max-cores <int>
   Use at most N CPU cores/jobs in parallel. If N is omitted or 'all', the limit is set to the number of available CPU cores. In case of cluster/cloud execution, this argument sets the maximum number of cores requested from the cluster or cloud

--jobs OR -j <int>
   Use at most N CPU cluster/cloud jobs in parallel. For local execution this is an alias for --cores (it is though recommended to use --cores in that case). Note: Set to 'unlimited' to allow any number of parallel jobs.

--dry-run OR -n
    Dry-run flag. Show all analysis to be done without running anything

--configfile <string>
    Specify or overwrite the config file of the workflow (see the docs). 

--decontam-host <boolean>
    Flag to decontaminate host during pre-processing. If set to True it will automatically downloads and uses the human-t2t-hla index

--outdir <string>
    Directory in which results will be written
    
--datadir <string>
    Directory in which the paired-end fasta files will be downloaded or already reside
    
--samplelist <string>
    Specify the sample_list.csv file with sample information 
```

The pipeline handles all processes. To run on a cluster, you can visit [Advanced Usage](https://github.com/holab-hku/vOMIX-MEGA/wiki/Advanced-Usage) for a detailed setup guide. To change the pipeline configuration, you may change the `config.yml` file or visit [Run & Configuration](https://github.com/holab-hku/vOMIX-MEGA/wiki/Run-&-Configuration) for a detailed run and configuration explanation. 

> **Note:** Conda environments for each module will be installed automatically at the beginning of the command. Databases will be downloaded for each software automatically before the command is run.

# ⚙️ Troubleshooting Guide

We have specific guidelines for troubleshooting vOMIX-MEGA so we can help you out in your analysis journey as efficiently as possible! If you run into any unexpected errors, warnings, etc. please visit our [Troubleshooting Guide](https://github.com/holab-hku/vOMIX-MEGA/wiki/Troubleshooting).
