# Introduction | 简介

Using this package requires basic Python programming knowledge, including basic python gramma and package installation via pip and Conda.

The following environment setup are available for either of them, but Conda virtual environment is recommended and introduced in this tutorial. 

**[Important]** Please choose either of them, rather than doing all of them

> 使用这个软件包需要使用者有基本的Python编程基础知识，包括基本的Python语法和通过pip和Conda安装包的能力
>
> 使用以下的任意一种方法来搭建环境都是可以的，但是对于新手来说，还是比较推荐使用Conda的虚拟环境
>
> **[重要]** 选其中任意一种就可以，而不是把所有的都做一遍

* Pure Python Environment (纯Python环境)

  * [1] :-1: [Without package management](#Option 1: Without package management (不用包管理)) (不进行包管理) 

  * [2] :ok_hand: [Use `virtualenv` to manage packages](#Option 2: Use virtualenv to manage packages (使用虚拟环境)) (使用虚拟环境进行包管理) 

* [3] :+1: [Conda Environment](#Option 3: Conda) (基于Conda的环境)

---

Please download the `requirements.txt` document with the package source code, or solely download from [here](https://github.com/HowcanoeWang/EasyIDP/blob/master/requirements.txt)

> 请先下载伴随源码的`requirements.txt`文件，或[单独下载](https://github.com/HowcanoeWang/EasyIDP/blob/master/requirements.txt)

# Python

## Option 1: Without package management (不用包管理)

Here assuming the user has python3 and pip installed in the computer, and in the command line, the following operation works:

>   这边假设用户已经把Python3和pip成功安装到电脑上，然后在命令行里也可以成功的进行如下指令：

```bash
C:\Users\xxx> python --version
Python 3.7.3
C:\Users\xxx> pip --version
pip 19.2.3
```

Then install the packages required by:

>   然后通过下面的方法来安装所需要的包：

```bash
C:\Users\xxx> cd C:\path\to\source\code
C:\path\to\source\code> pip install -r requirements.txt
```

For users in China mainland where has slow internet connection to PyPi, can use Tsinghua source to accelerate:

>   位于中国大陆区域的用户，可以用清华源来进行提高下载速度：

```bash
c:\path\to\source\code> pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple
```

## Option 2: Use virtualenv to manage packages (使用虚拟环境)

Install packages directly into python may cause package version confliction with other projects, here recommend using `virtualenv` package to make standalone environment for each project.

>   直接把项目依赖安装到python默认的环境里，有可能与其他的项目起冲突，这边建议使用`virtualenv`这个包来对每个

```bash
C:\Users\xxx> pip install virtualenv
```

After installation, using the following script to make a new environment

>   安装完之后，使用下面的代码来新建环境

```bash
C:\Users\xxx> cd C:\path\to\source\code
C:\path\to\source\code> virtualenv venv
```

It will generate a folder named `venv` in the project folder

>   他会在项目文件夹下新建一个叫`venv`的文件夹

```
C:\path\to\source\code
├─easyidp
├─easyric
├─example
├─venv
readme.md
requirements.txt
```

Using this script to activate previous generated environment, it will mark a brackets before paths

>   使用下面的代码来激活刚刚修建的环境，他会在前面激活一个括号

```bash
# for windows
C:\path\to\source\code> venv\Scripts\activate.bat
(venv) C:\path\to\source\code>

# for linux
path/to/source/code$ source VenvName/bin/activate
(venv) path/to/source/code$
```

Install packages like Option 1:

>   类似于上面方法一的安装包：

```bash
(venv) C:\path\to\source\code> pip install -r requirements.txt

# for China mainland user:
(venv) C:\path\to\source\code> pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple
```

Using the following script to exit the environment

>   使用下面的代码来退出虚拟环境

```bash
# for windows
(venv) C:\path\to\source\code> deactivate

# for linux
(venv) path/to/source/code$ deactivate
```

Delete the folder `venv` directly to delete environment

>   直接删除`venv`文件夹即可直接删除虚拟环境

# Option 3: Conda

Conda using the same virtual environment idea, so firstly, you need to generate a new environment

>   Conda也使用了上面的虚拟环境的概念，所以首先需要新建一个新的环境

```bash
C:\User\xxx> conda create -n EasyIDP python=3.7
```

When you install Anaconda with Anaconda Navigator, you can using GUI to generate the same environment

>   当你安装的时发行版的Anaconda时，他的Anaconda Navigator提供了新建环境的界面操作

[[static/environment-setup/anaconda_navigator.jpg]]

Scripts to activate Conda environment：

>   激活Conda环境的命令：

```bash
C:\User\xxx> conda activate EasyIDP
(EasyIDP) C:\User\xxx>
```

Scripts to exit Conda environment:

>   退出Conda环境的命令：

```bash
(EasyIDP) C:\User\xxx> conda deactivate
C:\User\xxx>
```

Scripts to delete Conda environment:

>   删除Conda环境的命令

```bash
# ensure you exit the env
C:\User\xxx> Conda remove -n EasyIDP --all
```

Script to install required packages

>   安装依赖的包

```bash
(EasyIDP) C:\User\xxx> conda install --file "requirements.txt"

# or using pip
(EasyIDP) C:\User\xxx> pip install -r requirements.txt
```

For users in China mainland, please search how to using Tsinghua Conda source, or refer to this [link](https://www.jianshu.com/p/7e663bb0d904)

>   对于位于中国大陆的用户, 请自行百度如何修改Conda为清华源，或参考这个[链接](https://www.jianshu.com/p/7e663bb0d904)

```bash
# for China mainland user
(EasyIDP) C:\path\to\source\code> pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple
```

