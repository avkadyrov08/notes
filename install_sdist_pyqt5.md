
# install pyqt5 from sdist

https://conda-forge.org/docs/maintainer/knowledge_base.html#switching-blas-implementation
https://www.riverbankcomputing.com/static/Docs/PyQt5/installation.html#installing-from-wheels
https://stackoverflow.com/questions/21098805/unknown-modules-in-qt-svg

```{bash}
env=env1
conda create -n $env
conda activate $env

conda install -y -c conda-forge "libblas=*=*mkl" ipython ipykernel numpy scipy sympy numba
pip install matplotlib pyqtgraph
pip install PyQt5-sip

pip install PyQt-builder
sudo apt install -y libqt5svg5-dev libqt5opengl5-dev

wget https://files.pythonhosted.org/packages/8e/a4/d5e4bf99dd50134c88b95e926d7b81aad2473b47fde5e3e4eac2c69a8942/PyQt5-5.15.4.tar.gz
tar -xvzf PyQt5-5.15.4.tar.gz
cd PyQt5-5.15.4
sip-install --jobs 10
```

```{bash}
conda create -n env0 -c conda-forge "libblas=*=*mkl" ipython ipykernel numpy scipy sympy numba
```
