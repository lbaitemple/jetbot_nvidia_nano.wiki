Welcome to the jetbot_nvidia_nano wiki!
https://learnopencv.com/how-to-convert-a-model-from-pytorch-to-tensorrt-and-speed-up-inference/

https://github.com/Rapternmn/PyTorch-Onnx-Tensorrt

```
sudo apt install -y python3-skimage  python3-skimage-lib
sudo apt-get install python3-opencv -y
sudo apt install protobuf-c-compiler protobuf-compiler   libprotobuf-dev  -y
sudo pip3 install scikit-build opencv-python 
sudo pip3 install albumentations==0.4.5
sudo pip3 install torchvision --upgrade
sudo pip3 install onnx
sudo pip3 install pycuda 
```

### add .bashrc
```
echo "export CUDA_HOME=/usr/local/cuda">> ~/.bashrc
echo "export LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:/usr/local/cuda/lib64:/usr/local/cuda/extras/CUPTI/lib64">> ~/.bashrc
echo "export PATH=$PATH:${CUDA_HOME}/bin">> ~/.bashrc

source ~/.bashrc
```

```
wget https://raw.githubusercontent.com/jkjung-avt/tensorrt_demos/master/ssd/install_pycuda.sh
chmod +x install_pycuda.sh
./install_pycuda.sh
```