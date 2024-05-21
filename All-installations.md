## Old Compas Installation
(via your Anaconda Terminal)
    
    (base)  conda create -n your_env_name -c conda-forge python=3.8 compas=0.16.5 --yes
    (base)  conda activate your_env_name

## Compas 2 Installation
(via your Anaconda Terminal)

    (base)  conda create -n your_env_name -c conda-forge compas_fab
    (base)  conda activate your_env_name

## on Rhino 7

### Installation of Compas 

    (your_env_name) python -m compas_rhino.install -v 7.0

### Installation of dependencies in editable mode

    (your_env_name) pip install -e your_filepath_to_assembly_information_model
    (your_env_name) python -m compas_rhino.install -p assembly_information_model -v 7.0  

## on Rhino 8

### Installation of COMPAS FAB on Rhino from PyPI on Cpython

    (your_env_name) python -m compas_rhino.print_python_path
    (your_env_name) C:\Users\your_user_name\.rhinocode\py39-rh8\python.exe -m pip install compas_fab

### Installation of dependencies on Cpython

    (your_env_name) your_py39-rh8_path -m pip install your_filepath_to_assembly_information_model

### Installation of COMPAS FAB on Rhino on Ironpython

    (your_env_name) python -m compas_rhino.install -v 8.0

### Installation of dependencies on Ironpython

    (your_env_name) your_py27-rh8_path -m pip install your_filepath_to_assembly_information_model
