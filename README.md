# Medical AI Tutorial

의료 인공지능 연구를 위한 무료 실습 가이드

<a href="https://wikidocs.net/book/10449"><img src="cover_image.jpg" width="300"></a>

---

이 저장소는 『[의료영상 AI 연구 실전: 개발환경 구축부터 논문 작성까지](https://wikidocs.net/book/10449)』(조상욱·최예원 지음, 위키독스)의 실습 코드를 모아 둔 곳입니다. 책에 나오는 코드를 Day마다 Jupyter 노트북 하나로 옮겼습니다. 책 본문은 위키독스에서 무료로 읽을 수 있습니다.

Code for a free Korean online book on medical imaging AI research. One Jupyter notebook per chapter.

## Topics
- Medical Image Processing
- DICOM & NIfTI
- Radiomics & PyRadiomics
- Machine Learning
- Explainable AI (SHAP)
- Survival Analysis

## Free Online Book
https://wikidocs.net/book/10449

## 새소식
**2026.12.02** - 전자책 ISBN과 인용 방법을 추가했습니다.

**2026.11.24** - 저장소를 열었습니다.

## 파일 구성

| 폴더 이름 | 설명 |
|:--|:--|
| part2_python_basics | II부 파이썬 기초 (01~07) |
| part3_tabular_data | III부 정형 데이터 (08~14) |
| part4_text_data | IV부 텍스트 데이터 (15~16) |
| part5_image_data | V부 이미지 데이터 (17~23) |
| part6_medical_imaging | VI부 의료영상 데이터 (26~32) |
| part7_machine_learning | VII부 머신러닝 (33~50) |
| part8_applied | VIII부 응용 5문제 |

파일 이름 맨 앞의 숫자가 책의 Day 번호입니다. I부(00-1~00-4)는 설치 명령만 있고 24, 25, 34는 코드가 없어서 노트북을 만들지 않았습니다. 코드 해설은 책을 참고하세요.

## 노트북 목록

**[I. 기본 환경 세팅](https://wikidocs.net/206501)**

| 책 (위키독스) | 노트북 |
|:--|:--|
| [00-1. 아나콘다(Anaconda) 설치 및 개발환경 설정](https://wikidocs.net/254425) |  |
| [00-2. Anaconda 가상환경 생성, 삭제 및 활성화](https://wikidocs.net/254428) |  |
| [00-3. 필요한 라이브러리 설치](https://wikidocs.net/254429) |  |
| [00-4. 주피터 노트북(Jupyter Notebook) 설치 및 사용법](https://wikidocs.net/254431) |  |

**[II. 파이썬 기초 다루기](https://wikidocs.net/206508)**

| 책 (위키독스) | 노트북 |
|:--|:--|
| [01. Hello world!](https://wikidocs.net/206515) | [01_hello_world.ipynb](part2_python_basics/01_hello_world.ipynb) |
| [02. 리스트 / 튜플 I](https://wikidocs.net/206702) | [02_lists_tuples_1.ipynb](part2_python_basics/02_lists_tuples_1.ipynb) |
| [03. 리스트 / 튜플 II](https://wikidocs.net/206871) | [03_lists_tuples_2.ipynb](part2_python_basics/03_lists_tuples_2.ipynb) |
| [04. Dictionary](https://wikidocs.net/207258) | [04_dictionary.ipynb](part2_python_basics/04_dictionary.ipynb) |
| [05. 반복 / 조건](https://wikidocs.net/206983) | [05_loops_conditions.ipynb](part2_python_basics/05_loops_conditions.ipynb) |
| [06. 함수화](https://wikidocs.net/206985) | [06_functions.ipynb](part2_python_basics/06_functions.ipynb) |
| [07. Class](https://wikidocs.net/207088) | [07_class.ipynb](part2_python_basics/07_class.ipynb) |

**[III. 정형 데이터 다루기](https://wikidocs.net/206510)**

| 책 (위키독스) | 노트북 |
|:--|:--|
| [Dataset소개](https://wikidocs.net/207333) |  |
| [08. Pandas CSV, Excel 파일 읽기 및 저장](https://wikidocs.net/207091) | [08_pandas_read_write.ipynb](part3_tabular_data/08_pandas_read_write.ipynb) |
| [09. 테이블 데이터 탐색과 선택](https://wikidocs.net/207092) | [09_explore_select.ipynb](part3_tabular_data/09_explore_select.ipynb) |
| [10. 테이블 데이터 조작 I](https://wikidocs.net/206995) | [10_table_manipulation_1.ipynb](part3_tabular_data/10_table_manipulation_1.ipynb) |
| [11. 테이블 데이터 조작 II](https://wikidocs.net/207032) | [11_table_manipulation_2.ipynb](part3_tabular_data/11_table_manipulation_2.ipynb) |
| [12. Pandas 데이터 정제: 결측치 및 중복 데이터 처리](https://wikidocs.net/207033) | [12_table_cleaning.ipynb](part3_tabular_data/12_table_cleaning.ipynb) |
| [13. 데이터 정규화(Normalization): StandardScaler, MinMaxScaler](https://wikidocs.net/207034) | [13_clinical_data_normalization.ipynb](part3_tabular_data/13_clinical_data_normalization.ipynb) |
| [14. 시간데이터 처리](https://wikidocs.net/207038) | [14_time_data.ipynb](part3_tabular_data/14_time_data.ipynb) |

**[IV. 텍스트 데이터 다루기](https://wikidocs.net/254091)**

| 책 (위키독스) | 노트북 |
|:--|:--|
| [15. 텍스트 읽기 / 쓰기](https://wikidocs.net/207039) | [15_text_files.ipynb](part4_text_data/15_text_files.ipynb) |
| [16. 정규표현식(Regular Expression) 사용법](https://wikidocs.net/207041) | [16_regular_expressions.ipynb](part4_text_data/16_regular_expressions.ipynb) |

**[V. 이미지 데이터 다루기](https://wikidocs.net/206511)**

| 책 (위키독스) | 노트북 |
|:--|:--|
| [17. numpy1](https://wikidocs.net/207045) | [17_numpy_1.ipynb](part5_image_data/17_numpy_1.ipynb) |
| [18. numpy2](https://wikidocs.net/207046) | [18_numpy_2.ipynb](part5_image_data/18_numpy_2.ipynb) |
| [19. numpy3](https://wikidocs.net/214833) | [19_numpy_3.ipynb](part5_image_data/19_numpy_3.ipynb) |
| [20. OpenCV 이미지 불러오기 및 저장](https://wikidocs.net/207047) | [20_opencv_read_write.ipynb](part5_image_data/20_opencv_read_write.ipynb) |
| [21. 기본 이미지 처리: 기하학적 변형 1](https://wikidocs.net/208928) | [21_resize_rotate.ipynb](part5_image_data/21_resize_rotate.ipynb) |
| [22. 기본 이미지 처리: 기하학적 변형 2](https://wikidocs.net/208017) | [22_crop_flip.ipynb](part5_image_data/22_crop_flip.ipynb) |
| [23. 이미지 색공간 변환](https://wikidocs.net/207050) | [23_color_spaces.ipynb](part5_image_data/23_color_spaces.ipynb) |

**[VI. 의료영상 데이터 다루기](https://wikidocs.net/206512)**

| 책 (위키독스) | 노트북 |
|:--|:--|
| [Dataset소개](https://wikidocs.net/209333) |  |
| [24. 의료영상종류(모달리티)의 이해 및 AI적용](https://wikidocs.net/207054) |  |
| [25. 의료영상 파일 형식: DICOM, NIfTI](https://wikidocs.net/207051) |  |
| [26. SimpleITK 사용법 및 의료영상 분석](https://wikidocs.net/207052) | [26_simpleitk.ipynb](part6_medical_imaging/26_simpleitk.ipynb) |
| [27. Image processing](https://wikidocs.net/207061) | [27_histogram_equalization_clahe.ipynb](part6_medical_imaging/27_histogram_equalization_clahe.ipynb) |
| [28. 의료영상 정규화(Image Normalization)](https://wikidocs.net/207066) | [28_image_normalization.ipynb](part6_medical_imaging/28_image_normalization.ipynb) |
| [29. Radiomics란? 의료영상 특징 추출의 개념](https://wikidocs.net/207064) | [29_radiomics_overview.ipynb](part6_medical_imaging/29_radiomics_overview.ipynb) |
| [30. PyRadiomics를 활용한 특징 추출(Feature Extraction)](https://wikidocs.net/207067) | [30_radiomics_feature_extraction.ipynb](part6_medical_imaging/30_radiomics_feature_extraction.ipynb) |
| [31. 머신러닝 특징 선택(Feature Selection) 방법](https://wikidocs.net/207068) | [31_feature_selection_lasso.ipynb](part6_medical_imaging/31_feature_selection_lasso.ipynb) |
| [32. Feature Visualization](https://wikidocs.net/207069) | [32_feature_visualization.ipynb](part6_medical_imaging/32_feature_visualization.ipynb) |

**[VII. 머신러닝 다루기](https://wikidocs.net/206513)**

| 책 (위키독스) | 노트북 |
|:--|:--|
| [Dataset소개](https://wikidocs.net/209334) |  |
| [33. 머신러닝 개념](https://wikidocs.net/206984) | [33_machine_learning_concepts.ipynb](part7_machine_learning/33_machine_learning_concepts.ipynb) |
| [34. 머신러닝 분석 프로세스](https://wikidocs.net/207070) |  |
| [35. 회귀모델과 성능평가](https://wikidocs.net/206993) | [35_regression_metrics.ipynb](part7_machine_learning/35_regression_metrics.ipynb) |
| [36. 머신러닝 분류 모델 및 성능평가 지표](https://wikidocs.net/207524) | [36_classification_metrics.ipynb](part7_machine_learning/36_classification_metrics.ipynb) |
| [37. 데이터 전처리](https://wikidocs.net/207072) | [37_data_preprocessing.ipynb](part7_machine_learning/37_data_preprocessing.ipynb) |
| [38. L1, L2 정규화 및 과적합(Overfitting) 방지](https://wikidocs.net/207073) | [38_l1_l2_regularization.ipynb](part7_machine_learning/38_l1_l2_regularization.ipynb) |
| [39. 회귀 모델1_Linear Regression](https://wikidocs.net/207074) | [39_linear_regression.ipynb](part7_machine_learning/39_linear_regression.ipynb) |
| [40. 회귀 모델2_다항 회귀](https://wikidocs.net/211632) | [40_polynomial_regression.ipynb](part7_machine_learning/40_polynomial_regression.ipynb) |
| [41. 분류모델1_Logistic Regression](https://wikidocs.net/207077) | [41_logistic_regression.ipynb](part7_machine_learning/41_logistic_regression.ipynb) |
| [42. 분류모델2_SVM](https://wikidocs.net/207078) | [42_svm.ipynb](part7_machine_learning/42_svm.ipynb) |
| [43. 분류모델3_Random Forest](https://wikidocs.net/213750) | [43_random_forest.ipynb](part7_machine_learning/43_random_forest.ipynb) |
| [44. 분류모델4_Gradient Boosting Machine](https://wikidocs.net/214029) | [44_gradient_boosting.ipynb](part7_machine_learning/44_gradient_boosting.ipynb) |
| [45. 비지도학습_K-means](https://wikidocs.net/207081) | [45_kmeans.ipynb](part7_machine_learning/45_kmeans.ipynb) |
| [46. 교차검증(Cross Validation) 및 K-Fold 실습](https://wikidocs.net/207082) | [46_cross_validation.ipynb](part7_machine_learning/46_cross_validation.ipynb) |
| [47. 설명 가능한 인공지능(XAI): SHAP Value 및 시각화](https://wikidocs.net/207084) | [47_shap.ipynb](part7_machine_learning/47_shap.ipynb) |
| [48. AutoML 개념](https://wikidocs.net/206987) | [48_automl.ipynb](part7_machine_learning/48_automl.ipynb) |
| [49. PyCaret AutoML을 활용한 회귀모델 개발](https://wikidocs.net/252385) | [49_pycaret_regression.ipynb](part7_machine_learning/49_pycaret_regression.ipynb) |
| [50. PyCaret AutoML을 활용한 분류모델 개발](https://wikidocs.net/207087) | [50_pycaret_classification.ipynb](part7_machine_learning/50_pycaret_classification.ipynb) |

**[VIII. 의료영상처리 응용 5문제](https://wikidocs.net/206506)**

| 책 (위키독스) | 노트북 |
|:--|:--|
| [1. Radiomics](https://wikidocs.net/211965) | [1_radiomics.ipynb](part8_applied/1_radiomics.ipynb) |
| [2. 이미지 기반 분류 - Classification](https://wikidocs.net/211967) | [2_classification.ipynb](part8_applied/2_classification.ipynb) |
| [3. 이미지 기반 회귀 - Regression](https://wikidocs.net/211966) | [3_regression.ipynb](part8_applied/3_regression.ipynb) |
| [4. 분할 - Segmentation](https://wikidocs.net/211968) | [4_segmentation.ipynb](part8_applied/4_segmentation.ipynb) |
| [5. 생존분석(Survival Analysis) 개념 및 실습](https://wikidocs.net/281286) | [5_survival_analysis.ipynb](part8_applied/5_survival_analysis.ipynb) |

## 요구사항
- 파이썬 3.x
- Jupyter Notebook

설치 방법과 Day마다 필요한 라이브러리는 책의 [I. 기본 환경 세팅](https://wikidocs.net/206501)에 있습니다. 설치하지 않고 노트북 맨 위의 Colab 버튼으로 열어도 됩니다.

## 실행 방법

```
$ git clone https://github.com/yeong22/medical-ai-tutorial.git
$ cd medical-ai-tutorial
$ jupyter notebook
```

노트북을 열고 위에서부터 차례로 실행합니다. 코드는 책과 똑같이 두었기 때문에 데이터 파일 경로는 각자 환경에 맞게 고쳐야 합니다.

## 데이터셋
데이터 파일은 저장소에 넣지 않았으니 책의 Dataset소개에 나온 곳에서 직접 받아 주세요.

* [III부 Dataset소개](https://wikidocs.net/207333) - 심부전, 코로나 임상시험
* [VI부 Dataset소개](https://wikidocs.net/209333) - COVID-QU-Ex
* [VII부 Dataset소개](https://wikidocs.net/209334) - 당뇨병, 유방암, 암 유전자 표현, 의료 보험

## 전자책
Day마다 끝에 있는 '오늘의 문제' 해답과 VIII부 응용 5문제 해설은 전자책에 싣습니다. 전자책(PDF)은 [위키독스](https://wikidocs.net/buy/ebook/10449)에서 살 수 있습니다. ISBN 979-11-23132-29-7

## 인용
이 코드를 쓰셨다면 책을 인용해 주세요.

조상욱, 최예원 (2026). 의료영상 AI 연구 실전: 개발환경 구축부터 논문 작성까지. 위키독스. ISBN 979-11-23132-29-7.

Cho, S., & Choi, Y. (2026). Hands-On Medical Imaging AI Research: From Environment Setup to Manuscript Preparation [in Korean]. WikiDocs. ISBN 979-11-23132-29-7. https://wikidocs.net/book/10449

```bibtex
@book{cho2026medicalimagingai,
  author    = {Cho, Sangwook and Choi, Yewon},
  title     = {의료영상 {AI} 연구 실전: 개발환경 구축부터 논문 작성까지},
  publisher = {WikiDocs},
  year      = {2026},
  isbn      = {979-11-23132-29-7},
  url       = {https://wikidocs.net/book/10449},
  note      = {In Korean. English title: Hands-On Medical Imaging AI Research: From Environment Setup to Manuscript Preparation}
}
```

## 라이선스
이 저장소의 소스 코드는 [Apache License 2.0](LICENSE)을 따릅니다. 책 본문의 글과 그림은 위키독스에 표시한 대로 CC BY-NC-ND입니다.

## 책의 오류
코드가 돌아가지 않거나 책에 잘못된 내용이 있으면 이 저장소의 [Issues](https://github.com/yeong22/medical-ai-tutorial/issues)나 위키독스 댓글로 알려 주세요.
