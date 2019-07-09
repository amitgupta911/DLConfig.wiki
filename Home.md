Welcome to the DLConfig wiki!
Create Env

Virtual Env in conda


1.Create an Env

->conda create --name myenv
->conda create -n myenv python=3.4
->conda create -n myenv scipy=0.15.0

2.Create Env from yml file

-> conda env create -f environment.yml

::::Create a simple env file:
name: stats
dependencies:
  - numpy
  - pandas

3.To check whether env has successfully been set up:
conda list

4. Activate env

conda activate myenv

5. Deactivate env

conda deactivate

Determining your current environment/list of envs

conda info --envs

Remove an envs
conda remove --name myenv --all