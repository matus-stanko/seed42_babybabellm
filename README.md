# Seed_42: Reproducing BabyBabelLM (Challenge 3)

Code and results for our reproduction of the English and Danish zero-shot evaluation (Table 6) of [BabyBabelLM](https://arxiv.org/abs/2510.10159), plus a bonus with Qwen3-0.6B.

This repository contains our SLURM job scripts, our modified `train.py`, environment files, training logs and evaluation results, plus the authors' unchanged model configuration (`small_config.json`) needed to run the training. The rest of the training and evaluation code comes from the authors' repositories:

- Training: [babylm-org/multilingual-training](https://github.com/babylm-org/multilingual-training)
- Evaluation: [babylm-org/multilingual-evaluation](https://github.com/babylm-org/multilingual-evaluation)

All jobs were run on the ITU HPC cluster with SLURM. See the report for hyperparameters, dataset versions and hardware.



## Running the code
 
For training, everything needed is inside `gpt2_training/` and `qwen3/training/`. Submit the GPT-2 job scripts from inside `gpt2_training/`, as they refer to `train.py`, `small_config.json` and `logs/` by relative path.     
For the Qwen3 bonus, submit the training job scripts from inside `qwen3/training/`. 

To run the evaluation script we modified you must download the tasks folder and evaluation data folder from their repository and put them in the `gpt2_evaluation/` folder here. You will also need to train your own local model following our training script and put the model checkpoints in a folder called "models" in the `gpt2_evaluation/` folder. Once that is done the code is runnable by cloning the repository and **running the scripts from the `gpt2_evaluation/` folder**.    
The Qwen3 evaluation scripts in `qwen3/evaluation/` use absolute paths from our HPC home directory (the location of the authors' `multilingual-evaluation` repository and of the trained model), so these paths must be changed to your own before running them.


## Structure
 
```
gpt2_evaluation/   evaluation of the released HF models (lm-eval job script, environment, outputs)
gpt2_training/     our GPT-2 training: modified train.py, the authors' small_config.json, job scripts, frozen requirements, logs
qwen3/training/    Qwen3-0.6B training job scripts and logs (Danish 10 ep, English 5 and 10 ep), train.py, qwen3_config.json, requirements_qwen.txt
qwen3/evaluation/  Qwen3 lm-eval job scripts, logs and result JSON files
```
