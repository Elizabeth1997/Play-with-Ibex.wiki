Welcome to the Play-with-Ibex wiki!

I try to run the main.py file of [ppi example](https://github.com/lightaime/deep_gcns_torch/blob/master/deepgcn_env_install.sh) on the remote server provided by Ibex, however the process was not going so well. I met several problems but fortunately they were solved eventually. I decide to recorded the issues I met, just in case someone else might have the similar problems happening.
<br>
Below is the content I exactly copy from the [deepgcn_env_install.sh](https://github.com/lightaime/deep_gcns_torch/blob/master/deepgcn_env_install.sh), which is used to create a new environment and some necessary extensional modules by conda.

***

source ~/.bashrc
<br> 
export PATH=/usr/local/cuda-10.0/bin:$PATH
<br>
export LD_LIBRARY_PATH=/usr/local/cuda-10.0/lib64:$LD_LIBRARY_PATH
<br>
conda create -n deepgcn
<br>
conda activate deepgcn
<br>
conda install -y pytorch=1.2.0 torchvision cudatoolkit=10.0 tensorflow=1.14.0 python=3.7 -c pytorch
<br>
pip install --verbose --no-cache-dir torch-scatter
<br>
pip install --verbose --no-cache-dir torch-sparse
<br>
pip install --verbose --no-cache-dir torch-cluster
<br>
pip install --verbose --no-cache-dir torch-spline-conv
<br>
pip install torch-geometric
<br>
pip install --upgrade tensorflow-graphics
<br>
pip install requests 
<br>
pip install tqdm

***

However, if you wanna run the code on the remote server, you need to be carefully cause there are several commands you should modify for running the code successfully.
The instruction which has been modified and can makes a successful installation is available [here](https://github.com/Elizabeth1997/Play-with-Ibex/blob/master/deepgcn_env_install.sh).
