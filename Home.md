# Predicting Customer Subscription to Term Deposit using Neural Network (Bank Marketing Dataset)
Can we predict which bank clients will subscribe to a term deposit based on their profile and marketing interactions?

## Goal
The goal of this project is to predict whether a client will subscribe to a term deposit based on demographic and interaction data provided by a Portuguese bank. This classification task uses a Neural Network model built in SAS Enterprise Miner to identify patterns in client behavior and improve marketing targeting strategies.

The project helps answer:

Which client attributes are most predictive of subscription behavior?
Can a neural network outperform baseline guessing methods?

## Setup & Methodology
### Dataset:

Source: UCI Machine Learning Repository
Records: 9,280 clients
Target variable: y (1 = subscribed, 0 = not subscribed)

### Steps Taken:

Data Input: Imported the Bank dataset into SAS Enterprise Miner.

Data Partitioning: Split into Training, Validation, and Test sets.

Modeling:

Used the Neural Network node (AutoNeural & Manual configuration)
<img width="821" height="796" alt="image" src="https://github.com/user-attachments/assets/0286f5f7-f545-4c28-a97c-97971d2930dd" />

Optimized parameters including number of hidden units and training iterations

Adjusted activation functions and backpropagation settings
<img width="932" height="556" alt="image" src="https://github.com/user-attachments/assets/81af2abb-28b4-44a4-aa64-db4ec53464a5" />
<img width="737" height="790" alt="image" src="https://github.com/user-attachments/assets/aa930aad-b53e-4401-862e-f25120bca5d9" />
<img width="862" height="644" alt="image" src="https://github.com/user-attachments/assets/3d0db166-a0dd-4bf2-be86-ccfc693632c8" />
<img width="903" height="469" alt="image" src="https://github.com/user-attachments/assets/21595cc7-e285-45e0-8eb3-0744d2fe9fa4" />
_ITER_: số vòng lặp (số lần cập nhật trọng số)
_AVERR_: Average Error Function – đại diện cho lỗi trung bình toàn bộ dữ liệu
_MISC_: Misclassification Rate – tỉ lệ dự đoán sai (trong classification task)
_VMISC_: Misclassification Rate cho tập validation (tập kiểm định)
_AIC_: Akaike’s Information Criterion – chỉ số chọn mô hình tốt (thấp là tốt)
<img width="709" height="783" alt="image" src="https://github.com/user-attachments/assets/8a982949-9faf-4513-b2d6-1784b682469a" />
<img width="704" height="318" alt="image" src="https://github.com/user-attachments/assets/0eb3c47f-11d8-454c-8b9a-7f77183847e3" />
<img width="499" height="682" alt="image" src="https://github.com/user-attachments/assets/d87dd800-6234-4411-b9f2-6ac3fe86aaa3" />
<img width="901" height="485" alt="image" src="https://github.com/user-attachments/assets/1561cc30-5dd8-4f84-b98d-9c8d4fee3441" />

Evaluation:

Assessed model performance using Misclassification Rate and Average Error
<img width="927" height="238" alt="image" src="https://github.com/user-attachments/assets/cb031842-680d-4cb3-8395-3414b74c6ea8" />

Compared model with baseline (50% misclassification, due to class balance)
<img width="784" height="772" alt="image" src="https://github.com/user-attachments/assets/3ea2b1d6-46e4-428f-ae83-204a4a7e1dc8" />
<img width="606" height="644" alt="image" src="https://github.com/user-attachments/assets/b99a8518-d478-4492-b485-c08be2ca01af" />

## Results

<img width="908" height="493" alt="image" src="https://github.com/user-attachments/assets/5e2ff9fb-12a5-43cd-9848-10c6b69f5fd2" />

Best Model: Initial manually tuned Neural Network
Validation Misclassification Rate: 26.36%
Test Misclassification Rate: 27.96%
Baseline Misclassification Rate: 50.00%

No evidence of overfitting – performance was stable across training, validation, and test sets

## Conclusion
The neural network model successfully identified complex nonlinear patterns that predict term deposit subscriptions, significantly outperforming baseline random prediction. Key takeaway:

Neural networks are effective tools for customer classification problems in financial services

They help banks improve the ROI of marketing campaigns by identifying likely responders

This project deepened my understanding of classification modeling, model evaluation, and the practical use of neural networks in business analytics using SAS Enterprise Miner.