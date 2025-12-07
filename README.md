

The code is built upon threestudio

## Installation
- Create a virtual environment:
```sh
# conda deactivate
# conda remove -n cfd --all -y
conda create -n OCD python=3.10 -y
conda activate OCD
```

- Install for cuda 11.8
```sh
conda install -c conda-forge cudatoolkit-dev -y # optional, cuda_runtime_api.h
conda install cudatoolkit=11.8 -y # optional
# torch2.1.1+cu118
pip install torch==2.1.1+cu118 torchvision --extra-index-url https://download.pytorch.org/whl/cu118
pip install ninja # optional, speed up compilation
pip install -r requirements-118.txt
```

- Install for cuda 12.1
```sh
conda install -c conda-forge cudatoolkit-dev -y # optional, cuda_runtime_api.h
conda install nvidia/label/cuda-12.1.0::cuda-toolkit -y # optional
# torch2.2.1+cu121
pip install torch==2.2.1+cu121 torchvision --extra-index-url https://download.pytorch.org/whl/cu121
pip install ninja # optional, speed up compilation
pip install -r requirements-121.txt
```

## Quick Start
OCD generation
```sh
python launch.py --train --gpu 0 --config configs/OCD.yaml system.prompt_processor.prompt="a delicious hamburger"
```
Combing OCD with CFD
```sh
python launch.py --train --gpu 0 --config configs/OCD.yaml system.prompt_processor.prompt="a delicious hamburger"
```

Testing OCD with Prompt "a delicious hamburger"
```sh
python launch.py --test --gpu 0 --config configs/OCD.yaml system.prompt_processor.prompt="a delicious hamburger" resume=""
```