# Review of Related Works (verified notes)

Project: *Detection of Distributed Denial-of-Service (DDoS) Attacks in Computer Networks Using Ensemble Machine Learning*.

**How these notes were produced.** Each entry below was written from the publisher's full-text page (MDPI HTML), with title, authors, venue, year and DOI cross-checked against Crossref. Where the paper does not say something, this file says "not stated"/"not located". Numbers come from the abstract, text or conclusion; tables and figures that were not machine-readable were not used. See `NOTES.md` for what could not be verified and which candidates were dropped. Always re-read the paper itself before citing a number in your proposal.

**Summary:** 12 peer-reviewed journal articles (all open access, MDPI), 2022-2025. DDoS-specific: [1]-[6]. General network intrusion detection: [7]-[11]. IoT botnet detection: [12]. Datasets covered: CIC-DDoS2019 [1][2][4][5], CICIDS2017/2018 [1][6][7][10][11], UNSW-NB15 [7][9][10], NSL-KDD [7][8], other [3][6][11][12] (self-generated SCADA data, InSDN, RoEduNet-SIMARGL2021, N-BaIoT). Two dataset papers (background only) are in `references_apa.md`.

---

## [1] Machine-Learning-Based DDoS Attack Detection Using Mutual Information and Random Forest Feature Importance Method

- **Citation number:** [1]
- **Title:** Machine-Learning-Based DDoS Attack Detection Using Mutual Information and Random Forest Feature Importance Method
- **Authors (in order):** Mona Alduailij; Qazi Waqas Khan; Muhammad Tahir; Muhammad Sardaraz; Mai Alduailij; Fazila Malik
- **Venue / year:** *Symmetry* (MDPI), 2022, vol. 14, issue 6, article 1095 (published 27 May 2022)
- **DOI:** 10.3390/sym14061095  
- **URL:** https://doi.org/10.3390/sym14061095
- **Type:** Journal article (peer-reviewed)

**Objective**

Detect DDoS attacks in cloud computing with fewer misclassifications. The stated primary objective is "to reduce misclassification error in DDoS detection" by selecting the most relevant features and comparing several classifiers.

**Methodology**

- **Datasets:** CICIDS 2017 (the Friday-evening log file: 225,711 instances, 79 features including the label) and CIC-DDoS2019 (one file, DrDoS_NTP: 1,209,961 instances, 84 input features). Binary label: benign vs DDoS.
- **Preprocessing:** label encoding of the class (0 = benign, 1 = DDoS).
- **Feature selection:** Mutual Information (MI) and Random Forest Feature Importance (RFFI); subsets of 16, 19 and 23 features were evaluated against all features.
- **Algorithms:** Random Forest (RF), Gradient Boosting (GB), Weighted Voting Ensemble (WVE; KNN, RF and CART decision tree as base learners), K-Nearest Neighbour (KNN), Logistic Regression (LR).
- **Metrics:** accuracy, precision, recall, F1 and confusion matrices.
- **Split/validation:** train/test ratio and cross-validation settings not stated in the article text.

**Results**

Abstract: accuracy of RF, GB, WVE and KNN with 19 features is 0.99; RF "misclassified only one attack as normal". Conclusion: overall accuracy of RF is 0.99993 with 16 features and 0.999977 with 19 features, better than the other methods. Per-model tables/figures were not machine-readable in the page text.

**Limitation**

No limitations stated. Future work stated by the authors: use wrapper feature-selection methods (e.g. sequential feature selection) with neural networks for DDoS and other attack detection.

**Reviewer note:** only one attack file from each dataset is used (CICIDS2017 Friday file; CIC-DDoS2019 DrDoS_NTP) with a binary label, and the train/test split is not reported in the text.

---

## [2] Real-Time Detection of DDoS Attacks Based on Random Forest in SDN

- **Citation number:** [2]
- **Title:** Real-Time Detection of DDoS Attacks Based on Random Forest in SDN
- **Authors (in order):** Ruikui Ma; Qiuqian Wang; Xiangxi Bu; Xuebin Chen
- **Venue / year:** *Applied Sciences* (MDPI), 2023, vol. 13, issue 13, article 7872 (published 4 July 2023)
- **DOI:** 10.3390/app13137872  
- **URL:** https://doi.org/10.3390/app13137872
- **Type:** Journal article (peer-reviewed)

**Objective**

Detect DDoS attacks against the SDN controller quickly and accurately. The authors propose a lightweight framework (EDRFS) that combines heterogeneous integrated feature selection with an optimised Random Forest and deploys the detector in a distributed way on SDN edge devices to use their spare computing power.

**Methodology**

- **Dataset:** CIC-DDoS2019; 82 features and about 330,000 records extracted (the paper reports the full dataset as ~80 million flows).
- **Preprocessing:** data-type conversion, feature encoding, default-value padding, redundant-data removal, data balancing, min-max normalisation to [0,1].
- **Feature selection:** integration of Variance, Mutual Information, Backward Elimination, Lasso (L1) and Random Forest selectors; 82 features reduced to 24.
- **Algorithm:** Random Forest with tuned sample rate, tree depth and number of estimators; distributed/edge deployment with a residual-weight random polling task scheduler; simulation in an SDN environment.
- **Split:** 67% training / 33% test.

**Results**

Abstract: accuracy, precision, recall and F-value all reach 99.99% and the prediction time is only 0.4 s; the authors report all metrics better than other DDoS detection methods in the same category.

**Limitation**

Not stated by the authors (the conclusion contains neither limitations nor future work).

**Reviewer note:** evaluation uses a single dataset (a ~330,000-record subset of CIC-DDoS2019) in a simulated SDN; the classifier is a single Random Forest rather than a multi-model ensemble.

---

## [3] Ensemble Learning Framework for DDoS Detection in SDN-Based SCADA Systems

- **Citation number:** [3]
- **Title:** Ensemble Learning Framework for DDoS Detection in SDN-Based SCADA Systems
- **Authors (in order):** Saadin Oyucu; Onur Polat; Muammer Türkoğlu; Hüseyin Polat; Ahmet Aksöz; Mehmet Tevfik Ağdaş
- **Venue / year:** *Sensors* (MDPI), 2024, vol. 24, issue 1, article 155 (published online 27 December 2023)
- **DOI:** 10.3390/s24010155  
- **URL:** https://doi.org/10.3390/s24010155
- **Type:** Journal article (peer-reviewed)

**Objective**

Detect DDoS attacks in SDN-based SCADA systems (renewable-energy context) by distinguishing normal from DDoS traffic with an optimised decision-tree-based ensemble learning approach.

**Methodology**

- **Dataset:** self-generated in a simulated topology (Mininet hosts, Open vSwitch, POX controller, sFlow-RT/InfluxDB/Telegraf collection, Modbus-TCP); described as 89 features, 420 normal and 3,780 attack samples (Table 1).
- **Preprocessing:** consistent formatting, duplicate removal, handling of missing values.
- **Feature selection:** MRMR (Minimum Redundancy Maximum Relevance).
- **Algorithms:** decision tree (baseline), Boosting (AdaBoost), Bagging and RUSBoost of decision trees; Bayesian optimisation of hyperparameters.
- **Validation:** 10-fold cross-validation; MATLAB.

**Results**

Decision tree: accuracy 91.33%, precision 91.94%, recall 90.71%, F1 91.32%. Ensemble models all above 92.5%, best Boosted Trees 92.9%. After Bayesian optimisation: AdaBoost 94.48%. With MRMR feature selection plus optimisation: 95.17% with 45 features. Conclusion: accuracy 95.2%, sensitivity 97.3%, specificity 94.8%.

**Limitation**

No limitations stated. Future work stated: further improve the method and extend it to other threats, and test it in real-world applications and at industrial scale.

**Reviewer note:** the dataset is small (about 4,200 samples as described) and generated by the authors in a simulation, so results are not comparable with public benchmarks such as CIC-DDoS2019.

---

## [4] Feature-Selection-Based DDoS Attack Detection Using AI Algorithms

- **Citation number:** [4]
- **Title:** Feature-Selection-Based DDoS Attack Detection Using AI Algorithms
- **Authors (in order):** Muhammad Saibtain Raza; Mohammad Nowsin Amin Sheikh; I-Shyan Hwang; Mohammad Syuhaimi Ab-Rahman
- **Venue / year:** *Telecom* (MDPI), 2024, vol. 5, issue 2, pp. 333-346 (published 17 April 2024)
- **DOI:** 10.3390/telecom5020017  
- **URL:** https://doi.org/10.3390/telecom5020017
- **Type:** Journal article (peer-reviewed)

**Objective**

Assess DDoS detection on CIC-DDoS2019 (SDN context) by comparing Natural Gradient Boosting (NGBoost) with CNN, Stochastic Gradient Descent (SGD), Decision Tree and Random Forest, using feature-selection-based preprocessing.

**Methodology**

- **Dataset:** CIC-DDoS2019 (separate training and testing files; 88 columns). Two attack types analysed: NetBIOS (labelled layer-7 in the paper) and SYN (layer-4).
- **Preprocessing/feature selection:** exploratory data analysis, removal of zero-valued columns, correlation-based feature selection; 16 features retained.
- **Algorithms:** Random Forest, Decision Tree, CNN, SGD, NGBoost.
- **Split:** 80% training / 20% testing. Metrics: accuracy, precision, recall, F1, confusion matrix.

**Results**

Accuracy as read from the text describing Figure 3: RF 0.99, CNN 0.98, SGD 0.96, NGBoost 0.93, Decision Tree 0.91. Precision, recall and F1 of RF and NGBoost lie between 0.95 and 1.00. The conclusion states RF, CNN and SGD with 16 features give the best precision, accuracy, recall and F1.

**Limitation**

No limitations stated. Future work stated: build the authors' own DDoS dataset in several contexts (SDN, IoT) using the 16 selected attributes.

**Reviewer note:** only two attack types (SYN, NetBIOS) are evaluated, and the text is internally inconsistent about CNN (accuracy 0.98 in Section 5.2.1, but "maximum at 0.85" for other metrics, and 0.96/0.93 in Section 5.3).

---

## [5] Feature-Optimized Machine Learning Approaches for Enhanced DDoS Attack Detection and Mitigation

- **Citation number:** [5]
- **Title:** Feature-Optimized Machine Learning Approaches for Enhanced DDoS Attack Detection and Mitigation
- **Authors (in order):** Ahmed Jamal Ibrahim; Sándor R. Répás; Nurullah Bektaş
- **Venue / year:** *Computers* (MDPI), 2025, vol. 14, issue 11, article 472 (published 1 November 2025)
- **DOI:** 10.3390/computers14110472  
- **URL:** https://doi.org/10.3390/computers14110472
- **Type:** Journal article (peer-reviewed)

**Objective**

Provide a feature-optimised, computationally efficient ML framework for DDoS detection and mitigation that could later be implemented in low-complexity real-time or hardware (FPGA) settings.

**Methodology**

- **Dataset:** CIC-DDoS2019 (benign vs DrDoS_DNS used for the plots and mitigation test).
- **Preprocessing:** data scaling; exclusion of non-contributing features (baseline of 10 features reported); PCA and t-SNE for visualisation.
- **Algorithms:** Logistic Regression, Decision Tree, Random Forest, Gradient Boosting, CatBoost; an adaptive two-tier mitigation step converts detector scores to rate limits.
- **Split:** random 60% training, 20% validation, 20% test; validation set used for hyperparameter tuning.

**Results**

Random Forest 99.85% accuracy, Decision Tree 99.78%, CatBoost 99.63%. The authors report improvements over previous work of 0.74% (RF), 1.53% (DT), 0.53% (CatBoost) and 4.7% (linear/logistic regression). On the DNS split, the mitigation scheme reports 98.58% accuracy and 98.66% F1 (TP = 808, FP = 1).

**Limitation**

No limitations section. Future work stated: implement the model on a KR260 FPGA and compare speed with conventional systems; the authors also recommend feature-importance work because parameters differ between datasets.

**Reviewer note:** the plots and mitigation test use the DrDoS_DNS split; I did not find an explicit statement that all CIC-DDoS2019 attack types were evaluated. The abstract and conclusion differ slightly on which model reaches 99.85% for mitigation.

---

## [6] Traffic Feature Selection and Distributed Denial of Service Attack Detection in Software-Defined Networks Based on Machine Learning

- **Citation number:** [6]
- **Title:** Traffic Feature Selection and Distributed Denial of Service Attack Detection in Software-Defined Networks Based on Machine Learning
- **Authors (in order):** Daoqi Han; Honghui Li; Xueliang Fu; Shuncheng Zhou
- **Venue / year:** *Sensors* (MDPI), 2024, vol. 24, issue 13, article 4344 (published 4 July 2024)
- **DOI:** 10.3390/s24134344  
- **URL:** https://doi.org/10.3390/s24134344
- **Type:** Journal article (peer-reviewed)

**Objective**

Improve detection speed and accuracy of IDSs for DDoS attacks in SDN/5G environments through a new feature-selection method (XRDI) based on feature-importance scoring, and verify it with real-time detection in an SDN simulation.

**Methodology**

- **Datasets:** InSDN (343,889 instances, 84 features; 68,424 normal, 275,465 attack of which 121,942 DDoS), CICIDS2017 and CICIDS2018 (16,233,002 instances, 80 features, 17% attacks).
- **Feature selection:** XRDI integrates importance scores from XGBoost, Random Forest, Decision Tree and Information Gain; 10 of 77 features selected (87.01% reduction).
- **Classifiers:** Decision Tree, Random Forest, SVM, Logistic Regression.
- **Real-time test:** deployed in an SDN simulation platform (10 runs).
- **Split ratio:** not located in the text.

**Results**

With all 77 features, accuracy on the three datasets is 99.98%, 99.97% and 100%. With the 10 XRDI features, DT and RF reach 99.97% on InSDN. With all 77 features the time cost on the three datasets is as high as 1.8144 s, 5.7898 s and 6.7074 s; it falls as features are removed (e.g. -70.97% for Logistic Regression on CICIDS2017 with the 10 XRDI features). Real-time test: average detection time 352.7098 ms, average prediction time 0.2304 ms.

**Limitation**

No limitations section. Future work stated: extend XRDI to other attack types (web attacks, SQL injection), distinguish DDoS subtypes (SYN flood, UDP flood), and collect data from a real SDN-based 5G network.

**Reviewer note:** the ensemble element is limited to tree-based importance scoring and RF; classifiers are single models.

---

## [7] Enhancing Network Intrusion Detection Using an Ensemble Voting Classifier for Internet of Things

- **Citation number:** [7]
- **Title:** Enhancing Network Intrusion Detection Using an Ensemble Voting Classifier for Internet of Things
- **Authors (in order):** Ashfaq Hussain Farooqi; Shahzaib Akhtar; Hameedur Rahman; Touseef Sadiq; Waseem Abbass
- **Venue / year:** *Sensors* (MDPI), 2024, vol. 24, issue 1, article 127 (published online 26 December 2023)
- **DOI:** 10.3390/s24010127  
- **URL:** https://doi.org/10.3390/s24010127
- **Type:** Journal article (peer-reviewed)

**Objective**

Improve the accuracy and precision of network intrusion detection (IoT context) with DRX, an ensemble voting classifier combining Decision Tree, Random Forest and XGBoost.

**Methodology**

- **Datasets:** NSL-KDD, UNSW-NB15, CIC-IDS2017 (multi-class).
- **Preprocessing:** min-max normalisation to [0,1]; SMOTE for class imbalance.
- **Algorithm:** voting ensemble (DT + RF + XGBoost); Python 3.9.
- **Split/validation:** 80% training / 20% testing; additional 10-fold cross-validation.

**Results**

Accuracy 99.88% (NSL-KDD), 99.93% (UNSW-NB15), 99.98% (CIC-IDS2017); false-positive rates 0.003, 0.001 and 0.00012 respectively. 10-fold cross-validation mean score 0.9772 on NSL-KDD (training accuracy 0.9976) and 0.991 on UNSW-NB15 (training accuracy 0.99).

**Limitation**

No limitations section. Future work stated: test on datasets with more classes, study DRX time utilisation versus other classifiers, try other algorithm combinations, and build hybrid ML+DL ensembles, including on IoT-derived datasets.

**Reviewer note:** SMOTE is listed among the pre-processing steps that precede the 80/20 split, so check for synthetic samples leaking into the test set when reusing this pipeline; the NSL-KDD cross-validation mean (0.9772) is lower than the headline 99.88%.

---

## [8] A Network Intrusion Detection Method Based on Bagging Ensemble

- **Citation number:** [8]
- **Title:** A Network Intrusion Detection Method Based on Bagging Ensemble
- **Authors (in order):** Zichen Zhang; Shanshan Kong; Tianyun Xiao; Aimin Yang
- **Venue / year:** *Symmetry* (MDPI), 2024, vol. 16, issue 7, article 850 (published 5 July 2024)
- **DOI:** 10.3390/sym16070850  
- **URL:** https://doi.org/10.3390/sym16070850
- **Type:** Journal article (peer-reviewed)

**Objective**

Improve accuracy and generalisation of network intrusion detection, addressing redundant features and asymmetric traffic distribution, with a Bagging-based ensemble.

**Methodology**

- **Dataset:** NSL-KDD; KDDTrain+ (125,973 instances) for training and KDDTest+ (22,544) for testing; labels converted to normal vs abnormal.
- **Preprocessing:** label encoding of protocol_type, service and flag; scaling to [0,1].
- **Feature selection:** Extremely Randomized Trees (ERT) weights.
- **Algorithms:** Bagging with CART, SVM and KNN base estimators (compared with Random Forest and AdaBoost); Bayesian optimisation of KNN; hard voting.

**Results**

The proposed BO-KNN-Bagging model achieves 82.48% accuracy on NSL-KDD, higher than the traditional ML algorithms and other methods compared. KNN-Bagging performed best among the integration methods.

**Limitation**

Stated by the authors: bagging gains depend on diversity but the base estimators use the same model and parameters, so gains may be limited; bagging has high computational overhead for complex learners or large datasets. Future work: ANN base estimators, boosting and stacking, and oversampling for minority classes.

---

## [9] Enhanced Intrusion Detection Systems Performance with UNSW-NB15 Data Analysis

- **Citation number:** [9]
- **Title:** Enhanced Intrusion Detection Systems Performance with UNSW-NB15 Data Analysis
- **Authors (in order):** Shweta More; Moad Idrissi; Haitham Mahmoud; A. Taufiq Asyhari
- **Venue / year:** *Algorithms* (MDPI), 2024, vol. 17, issue 2, article 64 (published 1 February 2024)
- **DOI:** 10.3390/a17020064  
- **URL:** https://doi.org/10.3390/a17020064
- **Type:** Journal article (peer-reviewed)

**Objective**

Build ML models that identify cyber-attacks and improve IDS performance, with lower false alarms, using UNSW-NB15.

**Methodology**

- **Dataset:** UNSW-NB15 (2,540,044 records per the conclusion).
- **Preprocessing:** exploratory data analysis, correlation-based feature selection, random sampling.
- **Algorithms:** Logistic Regression, SVM, Decision Tree, Random Forest; hyperparameter tuning and feature-importance experiments.
- **Split ratio:** not located in the text.

**Results**

Random Forest is best: accuracy 98.63%, F1 97.80%, false alarm rate 1.36%.

**Limitation**

Stated by the authors: more testing is needed on real network traffic; new features can be derived; experimenting on a balanced dataset and with deep learning is advised; accuracy close to 100% is still considered insufficient for an NIDS.

**Reviewer note:** Random Forest is the only ensemble method evaluated, and one dataset is used.

---

## [10] Enhancing Intrusion Detection Systems with Dimensionality Reduction and Multi-Stacking Ensemble Techniques

- **Citation number:** [10]
- **Title:** Enhancing Intrusion Detection Systems with Dimensionality Reduction and Multi-Stacking Ensemble Techniques
- **Authors (in order):** Ali Mohammed Alsaffar; Mostafa Nouri-Baygi; Hamed Zolbanin
- **Venue / year:** *Algorithms* (MDPI), 2024, vol. 17, issue 12, article 550 (published 3 December 2024)
- **DOI:** 10.3390/a17120550  
- **URL:** https://doi.org/10.3390/a17120550
- **Type:** Journal article (peer-reviewed)

**Objective**

Overcome the curse of dimensionality and the weakness of single classifiers on complex, imbalanced, multi-class traffic by combining dimensionality reduction with a multi-stacking ensemble (MSE).

**Methodology**

- **Datasets:** UNSW-NB15 (175,341 training + 83,332 test records, 44 features, 10 classes) and CICIDS2017 (2,830,743 instances, 78 attributes + label, 15 classes).
- **Preprocessing:** filtration, numeralisation, normalisation.
- **Dimensionality reduction:** LogitBoost-based feature selection (XGBRegressor) followed by ResNet feature extraction.
- **Algorithm:** three-level stacking: Decision Tree and Histogram-based Gradient Boosting at level 1; MLP1 meta-classifier plus Random Forest at level 2; MLP2 at level 3; k-fold cross-validation inside training.
- **Split:** merged dataset divided 80% training / 20% testing and validation.

**Results**

UNSW-NB15 multiclass: accuracy 90.29%, recall 90.29%, precision 90.45%, F1 89.87%. CICIDS2017 multiclass: accuracy, recall, precision and F1 all 99.69%. The authors report better performance than the state-of-the-art methods compared.

**Limitation**

Not stated by the authors (no limitations or future-work statement was found in the conclusion).

**Reviewer note:** only two datasets are used, and accuracy on UNSW-NB15 (90.29%) is markedly lower than on CICIDS2017.

---

## [11] Ensemble-IDS: An Ensemble Learning Framework for Enhancing AI-Based Network Intrusion Detection Tasks

- **Citation number:** [11]
- **Title:** Ensemble-IDS: An Ensemble Learning Framework for Enhancing AI-Based Network Intrusion Detection Tasks
- **Authors (in order):** Ismail Bibers; Osvaldo Arreche; Walaa Alayed; Mustafa Abdallah
- **Venue / year:** *Applied Sciences* (MDPI), 2025, vol. 15, issue 19, article 10579 (published 30 September 2025)
- **DOI:** 10.3390/app151910579  
- **URL:** https://doi.org/10.3390/app151910579
- **Type:** Journal article (peer-reviewed)

**Objective**

Help practitioners select models for network intrusion detection by systematically comparing 14 individual and ensemble methods (bagging, boosting, stacking, blending) with feature selection and optimisation in one framework (Ensemble-IDS).

**Methodology**

- **Datasets:** RoEduNet-SIMARGL2021 and CICIDS-2017 (note: not UNSW-NB15).
- **Preprocessing:** duplicate removal, mean imputation, label/ordinal encoding, naming standardisation.
- **Feature selection:** Information Gain and K-Best ANOVA F-score, top 10 features each.
- **Algorithms:** 14 methods over base learners such as neural networks and tree-based models (e.g. Random Forest, XGBoost, CatBoost, stacking, blending).
- **Validation:** hold-out test set; hyperparameter tuning and 3-fold stratified cross-validation on the training portion only; robustness test with Gaussian noise injected into 30% of test instances; code released. Hold-out ratio not located in the text.

**Results**

Ensembles outperform standalone models. RF and decision trees reach F1 = 1.0 on RoEduNet-SIMARGL2021; blending and bagging F1 > 0.996 on CICIDS-2017. Information-gain selection cut training time by 94% (abstract; 70-94% in the conclusion) with no loss of accuracy; XGBoost was fastest; stacking on RoEduNet-SIMARGL2021 needed over 23,000 s of training.

**Limitation**

Stated by the authors: concept drift, high retraining cost of complex ensembles (stacking), scalability in high-throughput networks, and exclusive use of supervised learning (unsupervised/semi-supervised methods suggested for zero-day attacks).

---

## [12] ELBA-IoT: An Ensemble Learning Model for Botnet Attack Detection in IoT Networks

- **Citation number:** [12]
- **Title:** ELBA-IoT: An Ensemble Learning Model for Botnet Attack Detection in IoT Networks
- **Authors (in order):** Qasem Abu Al-Haija; Mu’awya Al-Dala’ien
- **Venue / year:** *Journal of Sensor and Actuator Networks* (MDPI), 2022, vol. 11, issue 1, article 18 (published 9 March 2022)
- **DOI:** 10.3390/jsan11010018  
- **URL:** https://doi.org/10.3390/jsan11010018
- **Type:** Journal article (peer-reviewed)

**Objective**

Lightweight, anomaly-based detection of botnet attacks launched from compromised IoT devices (ELBA-IoT) using ensemble learning.

**Methodology**

- **Dataset:** N-BaIoT-2021: 611,359 normal samples and 7,737 botnet samples (Bashlite 4,737; Mirai 3,000) from five IoT devices.
- **Preprocessing:** correlation-coefficient feature selection, Z-score standardisation, shuffling.
- **Algorithms:** AdaBoosted, RUSBoosted and bagged decision trees and their ensemble (ELBA-IoT); Bayesian optimisation; MATLAB.
- **Validation:** random train/validation/test division plus k-fold cross-validation (k not located in the text).

**Results**

Detection accuracy 99.6% with 40 microseconds inference overhead; the authors report it as superior to other existing solutions.

**Limitation**

No limitations stated. Future work stated: deploy ELBA-IoT on physical IoT gateway devices (e.g. Raspberry Pi), study energy, memory and communication costs of low-power nodes, and produce a new IoT botnet dataset.

**Reviewer note:** the data are strongly imbalanced (7,737 malicious vs 611,359 normal) and the task is botnet detection, not DDoS specifically.

---
