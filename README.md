# census-block-ds-workflow

Sample DS workflow


## Prerequisites
### Anaconda (conda)
Go to https://www.anaconda.com/download/

- Choose appropriate operating system and download ``Python 3.11`` version
- Follow the installation instructions (for Windows user, also install **Anaconda Prompt**)
- To verify that Anaconda has been installed, run: ``conda --version``

## Create environment
First time setup:

```bash
conda env create -f environment.yml
EXPORT CENSUS_KEY="PASTE_KEY_HERE"
```

## Activate environment
```bash
conda activate census-block-ds-workflow
jupyter lab
```

## Deactivate environment
```bash
conda deactivate census-block-ds-workflow
```

