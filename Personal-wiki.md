Welcome to the Play-with-Ibex wiki!

I try to run the main.py file of [ppi example](https://github.com/lightaime/deep_gcns_torch/blob/master/deepgcn_env_install.sh) on the remote server provided by Ibex, however the process was not going so well. I met several problems but fortunately they were solved eventually. I decide to recorded the issues I met, just in case someone else might have the similar problems happening.

Below is the content I exactly copy from the [deepgcn_env_install.sh](https://github.com/lightaime/deep_gcns_torch/blob/master/deepgcn_env_install.sh), which is used to create a new environment and some necessary extensional modules by conda.
> 
However, if you wanna run the code on the remote server
`source ~/.bashrc

# make sure system cuda version is the same with pytorch cuda
# follow the instruction of Pyotrch Geometric: https://pytorch-geometric.readthedocs.io/en/latest/notes/installation.html
export PATH=/usr/local/cuda-10.0/bin:$PATH
export LD_LIBRARY_PATH=/usr/local/cuda-10.0/lib64:$LD_LIBRARY_PATH

conda create -n deepgcn
conda activate deepgcn
# make sure pytorch version >=1.2.0
conda install -y pytorch=1.2.0 torchvision cudatoolkit=10.0 tensorflow=1.14.0 python=3.7 -c pytorch

# command to install pytorch geometric
pip install --verbose --no-cache-dir torch-scatter
pip install --verbose --no-cache-dir torch-sparse
pip install --verbose --no-cache-dir torch-cluster
pip install --verbose --no-cache-dir torch-spline-conv
pip install torch-geometric
pip install --upgrade tensorflow-graphics
# install useful modules
pip install requests # sometimes pytorch geometric forget to install it, but it is in need
pip install tqdm`