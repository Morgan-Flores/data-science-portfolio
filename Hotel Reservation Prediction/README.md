# Hotel Booking Cancellations
## Introduction
My Random Forest model was able to predict hotel booking cancellations with 79% accuracy (AUC of 0.88) at the time of booking and caught 80% of real cancellations on about 65,700 unseen bookings. My firm was trying to determine if it could predict whether a booking will be canceled. This could then be presented to upper management who could set overbooking levels, target likely cancelers with deposit or reconfirmation policies, and forecast occupancy.
## Data and preprocessing
I used the Hotel Booking Demand dataset from Kaggle (Mostipak, 2020; Antonio et al., 2019): 119,390 bookings and 32 columns for arrivals from July 2015 to August 2017. The outcome is is_canceled.
### •	Dropped: company (94% missing), agent (an ID code), reservation_status and reservation_status_date (they reveal the outcome), assigned_room_type (set at check-in), and arrival_date_year (does not apply to future years).
### •	Missing values and duplicates: 492 rows missing country or children were removed, then 33,235 duplicate rows were dropped, leaving 85,663 bookings.
### •	Transformations: countries outside the top 9 were grouped as Other, categories were one-hot encoded (74 inputs), and inputs were standardized using the training data only.
### •	Modeling set: 10,000 canceled and 10,000 kept bookings were sampled so both outcomes are equally represented, then split 80% train / 20% test.
## Exploratory data analysis
Of the 85,663 cleaned bookings, 28% were canceled. The average lead time was 80 days, the average daily rate was €107, and about three-fifths of bookings (52,555) were at the City Hotel. Deposit type, lead time, sales channel, and country separate canceled from kept bookings most clearly.
### •	Deposit type: 95% of non-refund bookings canceled vs. 27% with No Deposit, though only 1,010 bookings were non-refund. This runs against intuition.
### •	Country and channel: Portuguese, Brazilian, and Italian guests canceled about 35–36% of the time vs. 19–26% for other top countries; the Online TA segment canceled 35% and Groups 28%.
### •	City vs. resort: the City Hotel canceled 30% of bookings vs. 24% at the Resort Hotel.
### •	Behavior: canceled bookings were made further ahead (median about 80 vs. 35 days), and cancellations fell as special requests rose (34% with none). April–August arrivals ran highest, peaking near 32% in July and August.
## Modeling and evaluation
Random Forest was the strongest model overall, with the neural network close behind. I compared logistic regression, a Random Forest, a Keras neural network, and BERT-mini model (a Hugging Face language model fine-tuned on each booking written as a sentence). Each model except BERT-mini was scored with 5-fold stratified cross-validation (CV) on the training set, with scaling redone inside each fold. I also used that same CV with a grid search to tune each model’s settings. The best Random Forest used 300 trees with no depth limit, and the best logistic regression used C = 1. The neural network’s training length was tuned with early stopping.
|Model	|CV accuracy	|Test accuracy|	Test AUC |Missed cancellations	|False alarms|
|-------|:-------------:|:-----------:|:--------:|:--------------------:| ----------:|
|Random Forest	|0.798	|0.790	|0.878	|398	|441
|Neural network	|0.783	|0.790	|0.875	|380	|462
|BERT-mini	|—	|0.764	|0.851	|434	|508
|Logistic regression	|0.749	|0.759	|0.838	|437	|525|

###### Note: BERT-mini was skipped because one training run takes about 10 minutes. All four were tested on the same 4,000 test bookings. AUC measures how well a model ranks bookings from least to most likely to cancel (1.0 = perfect, 0.5 = random guessing).

A missed cancellation costs more than a false alarm, because it leaves a room empty that could have been resold. The Random Forest and neural network tied on test accuracy (0.790); the Random Forest scored higher on CV accuracy and AUC, while the neural network missed fewer cancellations. CV and test accuracy match closely, so the results are stable. On approximately 65,700 bookings not used in modeling, the Random Forest held 78% accuracy, 80% recall on cancellations, and an AUC of 0.88. I did see precision fall from 0.78 to 0.49. This is because cancellations are rarer there (21% of bookings vs. 50% in the modeling set).
I also priced each mistake in euros. A missed cancellation was costed at the full booking revenue (daily rate × nights), since the room sits empty, and a false alarm at one night’s rate to relocate an overbooked guest. On the 4,000 test bookings, the neural network’s mistakes cost the least at about €174,581, compared with €192,835 for the Random Forest, €202,101 for logistic regression, and €225,204 for BERT-mini. Its edge comes from missing fewer cancellations, the more expensive mistake.
## Conclusion and Analysis
Lead time is the strongest predictor (0.135 of the Random Forest's importance), followed by daily rate (0.097), special requests (0.051), Portuguese guests (0.048), and parking requests (0.043). My EDA shows that longer lead times and Portuguese guests raise the chance of a cancellation, while special requests and parking requests lower it. This might be due to the fact that they signal a committed guest. Arrival day of month (0.074) and week number (0.067) also rank high, but this method favors features with many distinct values, so their effect is probably overstated. Non-refund deposits canceled 95% of the time but no longer rank among the top predictors, since only about 1% of bookings use them once duplicates are removed. This result is still a surprise and should be checked against how deposits are recorded.

## Next steps
There would need to be a talk with upper management to choose between the Random Forest and the neural network, which cost less in mistakes, and to determine if the results are reliable enough to score bookings as they arrive. My next steps would be:
### 1.	Score new bookings and route high-risk ones (long lead time, no special requests, Online TA or Portuguese bookings) to reconfirmation or overbooking.
### 2.	Review the cost assumptions with the revenue team, since the euro figures depend on them.
### 3.	Monitor accuracy after deployment and review how non-refund deposits are recorded.


















References
 Antonio, N., de Almeida, A., & Nunes, L. (2019). Hotel booking demand datasets. Data in Brief, 22, 41–49. https://doi.org/10.1016/j.dib.2018.11.126 · Mostipak, J. (2020). Hotel booking demand [Data set]. Kaggle. https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand

