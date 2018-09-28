### SUBJECT:
Detection and classification of brain tumor in MRI images  

### STATE OF THE ART ALGORITHMS:  
Deep CNN  
  
### DATASET:  
(BraTS13) https://www.smir.ch/BRATS/Start2013  
Each patient's got image made in 4 modalities
-T1, T1-C, T2, FLAIR + ground truth label
Patient data:  
High grade (20 patients)  
Low grade (10 patients)  
  
Synthetic data (SMIR):  
High grade (25 patients)  
Low grade (25 patients)  
  
Dimension of images:  
High grade (176, 261, 160)  
Low grade (176, 196, 216)  
  
### TASKS:  
1)reconstruction of paper https://arxiv.org/pdf/1505.03540.pdf  
2)dice, sens rock, auts, psnr, f-measure, precision recall.. page 15  
3)mind map  

### LIBRARIES:  
simpleitk                 1.1rc2                   py36_0    simpleitk/label/dev  
conda install -c simpleitk simpleitk  
conda install -c simpleitk/label/dev simpleitk 
Library for viewing 3D image data  
ITK is an open-source, cross-platform system that provides developers with an extensive suite of software tools for image analysis.  
provides developers with an extensive suite of software tools for image analysis  
  
keras                     2.2.2  
Keras is a high-level neural networks API, written in Python and capable of running on top of TensorFlow, CNTK, or Theano. It was developed with a focus on enabling fast experimentation. Being able to go from idea to result with the least possible delay is key to doing good research.

### GIT SCRIPT:
git clone https://github.com/pitek93/bachelor-s-thesis  
ls  
cd bachelor-s-thesis/  
ls  
git status  
touch test/txt  
touch test.txt  
vim test.txt  
git add .  
ls -la  
git status  
git commit -m "test"  
git push origin master  

