Very often installing tensorflow on GPU instance for transfer learning with speech commands lands into trouble:

**ImportError: No module named 'tensorflow.python.ops.gen_audio_ops'**

However installing  tf-nightly is a recomended way. This tutorial will help you will running the command : 
python tensorflow/examples/speech_commands/train.py .This tutorial is for tested with NVIDIA GPU , CUDA TOOLKIT 8.0, CUDNN 7 and Python 2.7

Steps:
1.Install NVIDIA drivers
2.Install CUDA toolkit
3.Install CUDNN with suported CUDA toolkit
4.Install tensorflow from sources.

1. Install NVIDIA drivers:
Compatible drivers can be found on NVIDIA driver download page.



