# Install Spark

The latest Spark version is currently 2.4.0 so that's the one I'm installing

> To pick a different version of Spark see http://spark.apache.org/downloads.html

## Download Spark

```
$ mkdir -p ~/opt/spark
$ cd ~/opt/spark
$ wget http://ftp.heanet.ie/mirrors/www.apache.org/dist/spark/spark-2.4.0/spark-2.4.0-bin-hadoop2.7.tgz
$ tar -xzf spark-2.4.0-bin-hadoop2.7.tgz
```

## Add Spark to PATH and set environment variables
Add the following line to ~/.profile

```
export PATH="$HOME/opt/spark/spark-2.4.0-bin-hadoop2.7/bin:$PATH"
export SPARK_HOME="$HOME/opt/spark/spark-2.4.0-bin-hadoop2.7"
export PYTHONPATH="$HOME/opt/spark/spark-2.4.0-bin-hadoop2.7/python/:$PYTHONPATH"
```
# Install Python

> see https://linuxhint.com/install-jupyter-notebook-ubuntu/

```
$ sudo apt-get update
$ sudo apt-get -y install python2.7 python-pip python-dev
```

Check version

```
$ python --version ; pip --version
Python 2.7.15rc1
pip 9.0.1 from /usr/lib/python2.7/dist-packages (python 2.7)
```

## Install IPython & Jupyter

```
sudo apt-get -y install ipython
sudo -H pip install jupyter
```
Try running 

```
$ ipython notebook 
```

## Install py4j

```
$ pip install py4j
```

## Running Pyspark

### In the pyspark shell

```bash
$ pyspark
```

```python
# SparkContext is available by default as sc
nums = sc.parallelize([1,2,3])
nums.collect()
```

### In the ipython shell
```bash
$ ipython
```

```python
# SparkContext needs to be initialized
import pyspark as ps 
sc = ps.SparkContext()
nums = sc.parallelize([1,2,3])
display(nums.collect())
```

### As a Jupyter notebook

```bash
$ ipython notebook
```

```python
import pyspark as ps 
from IPython.display import display
sc = ps.SparkContext()
nums = sc.parallelize([1,2,3])
display(nums.collect())
```

# Running the first pyspark job

Start pyspark
```
$ pyspark
```

Inspect the Spark Context
```
> sc.master
u'local[*]'
```
It tells us it is running in `local` mode and using all cores `[*]`

