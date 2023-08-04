<h1 align="center">DeepDebugger: Touch what you image</h1>
Official source code for ESEC/FSE 2023 Paper: 
<strong>DeepDebugger: An Interactive Time-Travelling Debugging Approach for Deep Classifiers</strong>

<p align="left">
    <a href=''>
      <img src='https://img.shields.io/badge/Paper-PDF-green?style=flat&logo=arXiv&logoColor=green' alt='Paper PDF'>
    </a>
  </p>
</p>

## Installation
### Dependencies
Please run the following commands in the command line:

```console
$ conda create -n dd python=3.8
$ conda activate dd
$ cd path/to/DeepDebugger
$ pip install -r requirements.txt
```
User should customize the version of pytorch according to their machine. The default version of pytorch is 1.10.0+cu113. 
```console
$ conda install pytorch torchvision torchaudio cudatoolkit=11.3 -c pytorch
```
Check which pytorch version to select from [here](https://pytorch.org/get-started/locally/)