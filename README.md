# SLA Word Retrieval Evaluation

## Models
- https://huggingface.co/tktung/sla_cpt

## Dataset
- https://huggingface.co/datasets/tvkain/sla

## Word retrieval task reference

Note: Exactly the same as sentence retrieval task 
Then only things changed is the data

- https://aclanthology.org/2024.loresmt-1.20.pdf

## Folder structure

`job_scripts`: Slurm job scripts


## Usage

### Using python

```
usage: wr_experiment.py [-h] --model_path MODEL_PATH --target TARGET [--device DEVICE]
                        [--artifact-out ARTIFACT_OUT] [--margin-variant MARGIN_VARIANT]

Word retrieval task with plotting

options:
  -h, --help            show this help message and exit
  --model_path MODEL_PATH
                        Folder with checkpoints or Hugging Face model ID
  --target TARGET       Target language ISO code
  --device DEVICE       Device to use (cuda or cpu)
  --artifact-out ARTIFACT_OUT
                        Folder to save JSON artifacts and plot
  --margin-variant MARGIN_VARIANT
                        Margin variant for scoring
```


### Using slurm

Run an experiment

```
cd job_scripts
sbatch wre.sh <path_to_env_file>
```

Example
```
sbatch wre.sh envs/uccix_llama2-13B_eng-gle.sh
```

Run all experiments in `envs` folder

Note: need to configure paths for local models

```
cd job_scripts
sbatch wre_all.sh
```

