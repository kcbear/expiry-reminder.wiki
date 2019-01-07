brew unlink python

brew install https://raw.githubusercontent.com/Homebrew/homebrew-core/f2a764ef944b1080be64bd88dca9a1d80130c558/Formula/python.rb

python3 --version

Python 3.6.5

***

https://www.tensorflow.org/install/pip


(venv) 192-168-1-7:~ hwchan$ pip list  # show packages installed within the virtual environment

Package    Version

---------- -------

pip        18.1   

setuptools 40.6.3 

virtualenv 16.2.0 

wheel      0.32.3 


***

`
**RuntimeError**: Python is not installed as a framework. The Mac OS X backend will not be able to function correctly if Python is not installed as a framework. See the Python documentation for more information on installing Python as a framework on Mac OS X. Please either reinstall Python as a framework, or try one of the other backends.
`


Create a file ~/.matplotlib/matplotlibrc there and add the following code: backend: TkAgg

***
Test the below python code in intellij:

import tensorflow as tf

from tensorflow import keras

import numpy as np

import matplotlib.pyplot as plt

print(tf.__version__)