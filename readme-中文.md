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

### B. 训练 CNN 来预测 LV的容积/体积 Train CNNs to predict the contours of the LV   

##### Part A 

1. 执行  bash CNN_A/run_train.sh  
	a) 首先对要拿来训练的图片数据进行预处理 
	b) 这部分代码里包含了很多版本的CNN 模型，每个版本中设置的参数不同而已。节省时间起见，你可以只选择3和6，效果差一些，但节省大约1/4的训练时间。使用GPU GTX 970,训练每个版本耗时3小时，单个案例预测耗时20s
	c) 然后加载训练好的 CNN 模型来预测所有案例的轮廓
	d) 抽取性别-年龄信息供后续过程中构建基于性别-年龄的默认模型。
如果你要对其他额外的案例进行预测，只需要执行run_test.sh脚本即可
2. 执行 bash CNN_A/run_test.sh  
	a) 预测测试用例中的轮廓
	b) 提取测试用例中的性别-年龄信息

##### Part B 

执行 python train.py  
CNN_B与CNN_A步骤类似

### C. 计算容量/体积 Calculate the volumes
综合所有已经处理得到的包含轮廓区域的结果，计算每个用例的容量/体积，使用训练数据集得到的simple models简易模型来校正系统误差，预测未知的容量/体积   
执行 ./train_pred.py   
其中使用1-700的测试用例得到下列模型，并生成最终要提交的文件.  
	a) sex-age model  
	b) largest-slice model  
	c) 4-channel model   
	d) CNN_B  
	e) CNN_A  
	d) CNN_A method2  
	f) average model to combine all the previous models

### D. 结论 
整个模型在train+validation 数据集上的分数是0.00936 test数据集上是0.009485
简便起见，你可以只允许CNN_A 中的 3和6 版本，train+validation 数据集上的分数是0.00970  test数据集上是0.00986


#### About hardware we used:  
* CNN_A: [NVIDIA GeForce GTX 970](http://maxwell.nvidia.com/gtx-970)
* CNN_B: [NVIDIA GeForce GTX 980Ti](http://maxwell.nvidia.com/gtx-980-ti)  

#### About software:  
* Python 2.7.6  
* CNN_A: cv2.__version__ = 3.1.0   
* CNN_B: cv2.__version__ = 2.4.12  

