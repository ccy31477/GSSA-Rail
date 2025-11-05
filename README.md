# GSSA-Rail
GSSA-Rail is a MaskDINO-based railway foreign object detection model that integrates a global perception mechanism and dual-level semantic enhancement modules, effectively improving the model’s feature representation and detection accuracy in complex scenarios.
Getting Started with GSSA-MaskDINO

This guide helps you set up the environment and dependencies to run GSSA-MaskDINO, a MaskDINO-based railway foreign object detection model with global perception and dual-level semantic enhancement.

1. Environment Requirements
Component	Version / Requirement
Python	3.8 – 3.10
PyTorch	≥ 2.1.0 (with CUDA support)
torchvision	Compatible with PyTorch version
CUDA	11.7 or 11.8
GCC	≥ 9.0
mmcv	≥ 2.1.0
mmcv-full	Compiled with matching CUDA
mmdet	≥ 3.1.0
detectron2	Optional for visualization and evaluation
numpy	≥ 1.23
opencv-python	≥ 4.7
pycocotools	≥ 2.0
matplotlib	≥ 3.7
2. Install via Conda (Recommended)
# Create a new Conda environment
conda create -n gssa_maskdino python=3.10 -y
conda activate gssa_maskdino

# Install PyTorch with CUDA
conda install pytorch torchvision torchaudio pytorch-cuda=11.8 -c pytorch -c nvidia

# Install dependencies
pip install numpy opencv-python matplotlib pycocotools

# Install MMCV (full version with CUDA)
pip install mmcv-full==2.1.0 -f https://download.openmmlab.com/mmcv/dist/cu118/torch2.1/index.html

# Install MMDetection
pip install mmdet==3.1.0

3. Optional Dependencies
# Detectron2 (for visualization or inference scripts)
python -m pip install 'git+https://github.com/facebookresearch/detectron2.git'
