This is the code that generates the 1st place solution to the second Annual Data science bowl competition. https://www.kaggle.com/c/second-annual-data-science-bowl

#### A. Download and prepare data  
根据自己的目录调整 **SETTINGS.py** 文件中目录配置项，从[Sunnybrook Cardiac Data](http://www.cardiacatlas.org/studies/sunnybrook-cardiac-data/) 中下载sunny-brook data set数据集(包括SCD_PatientData、SCD_CAPModels.zip (2.4 MB)、SCD_ManualContours.zip (1.4MB)和SCD_DeidentifiedImages.zip (2.6 GB))，从[Second Annual Data Science Bowl -Get the Data](https://www.kaggle.com/c/second-annual-data-science-bowl/data) 中下载如下数据：
validate 	.csv (2.77 kb)
.zip (5.16 gb)
train 	.zip (12.71 gb)
train.csv 	.zip (3.05 kb)
sample_submission_validate.csv 	.zip (3.12 kb)
test 	.zip (11.84 gb)
sample_submission_test 	.csv (1.02 mb)
solution 	.csv (22.26 kb)

将validate.csv 中的数据添加到 train.csv 文件的末尾，并将train.csv重命名为train_valid.csv

manual_data/ 目录包含了所有手动标记的图片和轮廓，使用manual_data/和sunny-brook data set数据集来训练CNN网络

### B. Train CNNs to predict the contours of the LV   

##### Part A

1. run >> bash CNN_A/run_train.sh  
	a) it preprocesses the image data for the CNN net to train.  
	b) it trains many version of the CNN models with different parameters. To save time, you can simply just run versions 3 and 6 and get a slightly worse result but 1/4 of the total amount of time. For each version of CNN, it takes about 3 hours to train on a GPU GTX 970, and 20 second to predict for each case.  
	c) it loads the trained CNN models and predicts the contours for all cases.  
	d) it extracts the sex-age inforamtion for later use to build sex-age based default model.   
If there are additional cases that you need to make predictions, just run the run_test.sh script:  
2. run >> bash CNN_A/run_test.sh  
	a) predicts the contours for test cases.   
	b) extracts the sex-age inforamtion for test cases.  

##### Part B 

run >>python train.py  
it runs similar steps for CNN_B

### C. Calculate the volumes
Combine (average) all the processed results that contains the area of the contours, calculate the volumes for each case, and fit simple models based on the train dataset to correct systematic errors, and predict for the unknowns.   

run >> ./train_pred.py   
It uses case 1-700 to fit the following simple models, and generates the final submission file.  
	a) sex-age model  
	b) largest-slice model  
	c) 4-channel model   
	d) CNN_B  
	e) CNN_A  
	d) CNN_A method2  
	f) average model to combine all the previous models

### D. Results
The full model gives a score on the train+validation set 0.00936, and test score 0.009485.

For simplicity, you can just run versions 3 and 6 from CNN_A, which gives train+valid score 0.00970 and test score 0.00986.

#### About hardware we used:  
* CNN_A: [NVIDIA GeForce GTX 970](http://maxwell.nvidia.com/gtx-970)
* CNN_B: [NVIDIA GeForce GTX 980Ti](http://maxwell.nvidia.com/gtx-980-ti)  

#### About software:  
* Python 2.7.6  
* CNN_A: cv2.__version__ = 3.1.0   
* CNN_B: cv2.__version__ = 2.4.12  

