
pdf
ML_Project_Doc…-61501653.pdf
836 KB
docx
ML_Project_Doc…f952e270.docx
659 KB
تقدر تقلل الكلام شويه بحيث يبقي 15 صفحه كله و يبقي شكله احترافي اكتر من كده
Omar Ashour
تقدر تقلل الكلام شويه بحيث يبقي 15 صفحه كله و يبقي شكله احترافي اكتر من كده
بقى 15 صفحة بالظبط: الغلاف + 14 صفحة محتوى.

اتشال شكلين (توزيع الـ runtime، ووسيط الإيراد حسب السنة) وجدولين (الملفات المصدرية وملخص الـ clustering)، وأرقامهم موجودة في النص. والنص اتقص من 6700 كلمة لـ 5500 من غير ما يتشال أي قسم.

الشكل: تسلسل العناوين اتوحّد، وكل تعليقات الأشكال والجداول بقت على نفس الحافة وبنفس الستايل، والأرقام اتظبطت على الترقيم الجديد، ومفيش عنوان واقع في آخر صفحة لوحده.

حاجة صغيرة: صفحة 10 فيها فراغ في الآخر لأن جدول نتايج الموديلات مش بيتقسم على صفحتين فنزل كتلة واحدة لصفحة 11. لو مضايقك أقدر أظبطه وأخليها 14 صفحة.
pdf
ML_Project_Doc…n-69ff1087.pdf
755 KB
docx
ML_Project_Doc…24865165.docx
580 KB
ظبطه
Omar Ashour
ظبطه
بقى 14 صفحة: الغلاف + 13 صفحة محتوى، ومفيش صفحة فيها فراغ كبير.

اللي عملته: قصّيت 4 سطور من قسم 7 ونقلت جدول شبكات البحث فوق شوية، فقسم 8 وجدول مقارنة الموديلات بقوا يبدأوا من غير ما ينطوا لصفحة جديدة. وكمان قصّيت شوية كلام زايد في كام قسم ونزّلت 4 أشكال سنتيمترات بسيطة عشان تقعد في صفحاتها.

كل الأرقام زي ما هي، ومفيش قسم اتشال، والغلاف زي ما هو صفحة 1.
pdf
ML_Project_Doc…n-94b2f1bd.pdf
750 KB
docx
ML_Project_Doc…2893dd39.docx
579 KB
اعملي فيديو بيشرح كل ال models اللي تم استخدامها في النوتبوك و ازاي و ليه تم استخدامها
Omar Ashour
اعملي فيديو بيشرح كل ال models اللي تم استخدامها في النوتبوك و ازاي و ليه تم استخدامها
الصوت جاهز (١١:٤٠ دقيقة كلام) و بجمّعه على السلايدز دلوقتي. الفيديو بياخد شوية وقت عشان ٢٦ سلايد.
Omar Ashour
اعملي فيديو بيشرح كل ال models اللي تم استخدامها في النوتبوك و ازاي و ليه تم استخدامها
الفيديو جاهز. ١١:٥١ دقيقة، ٢٦ سلايد، كل موديل: اتعمل ليه، ازاي، و نتيجته.

الصوت على كل سلايد بطوله بالظبط فمفيش جملة مقطوعة. مرفق كمان الـ PDF بالسلايدز لو عايز تعرض منه.
pdf
ML_Video_Slides-2b34188d.pdf
1.8 MB
الفيديو التاني: EDA و الـ feature engineering. ١٠:٥٢ دقيقة، ٢٤ سلايد، كل سلايد مربوطة بالسكشن اللي جاية منه و بمكانها في النوتبوك بتاعك. مرفق الـ PDF كمان.

حاجة بالمناسبة: section-12 اللي في الزيب مش سكشن EDA، ده فورم customtkinter مع SQL Server، فمخدتش منه حاجة.
pdf
ML_EDA_FE_Slid…-9920e906.pdf
1.8 MB
اشرح لي ال EDA  عشان مفهمتهوش و ابعته غلي التطبيق
Omar Ashour
اشرح لي ال EDA عشان مفهمتهوش و ابعته غلي التطبيق
هعملك صفحة واحدة تشرح ال EDA من الأول، على داتا مشروعك نفسها، خطوة خطوة: عملنا ايه، ليه، و الرقم يعني ايه.

هبعتهالك على التطبيق أول ما تخلص.
Omar Ashour
اشرح لي ال EDA عشان مفهمتهوش و ابعته غلي التطبيق
الصفحة جاهزة و بعتهالك على التطبيق: ١٤ خطوة EDA بالترتيب، كل خطوة السؤال و اللي عملته و الرقم و معناه و سطر تقوله. و فيها ٨ أسئلة تجرب نفسك فيها.
e3ml read.me ll project
Omar Ashour
e3ml read.me ll project
الـ README جاهز. فيه وصف المشكلة، الداتا، طريقة التشغيل، الموديلات بإعداداتها، جدول النتايج، و الحدود بتاعة الشغل.

حاجة مهمة: النوتبوك بيقرا tmdb_5000_credits.csv كمان مش الـ movies بس، فخليها جنبه في نفس الفولدر قبل ما تعمل Run all.
md
README-a1ea2758.md
7 KB

Movie Revenue Prediction (TMDB 5000)
This project predicts a film's box office revenue from information available before release: budget, runtime, release year and month, and original language. Four regression models were trained on 3,376 TMDB films, the tree-based ones were tuned with grid search, and the models were compared by cross-validated RMSE on log revenue. The best model is saved to disk and used by a small desktop GUI.

Dataset
Two CSVs from the TMDB 5000 dataset:

tmdb_5000_movies.csv: 4,803 rows x 20 columns (budget, genres, homepage, id, keywords, original_language, overview, popularity, production_companies, production_countries, release_date, revenue, runtime, spoken_languages, status, tagline, title, vote_average, vote_count).
tmdb_5000_credits.csv: 4,803 rows x 4 columns (movie_id, title, cast, crew). Merged on id = movie_id. Neither file has duplicate IDs, so the merged frame is 4,803 x 24.
The target is revenue in USD: median 19.17M, mean 82.26M, max 2.79B. The distribution is heavily right-skewed, and 1,427 films report a revenue of 0, which means "not reported" rather than "earned nothing".

Cleaning before modelling:

Dropped the 1,427 films with revenue == 0, leaving 3,376 rows. This is the modelling set.
runtime: 35 zero values and 2 missing values treated as missing (1 missing value is left after the revenue filter).
budget: 147 zero values treated as missing and flagged in a new budget_missing column, so the models can impute the amount without losing the fact that it was never reported.
release_date parsed to datetime and split into release_year and release_month.
genres (JSON text) parsed into lists and one-hot encoded into 19 genre columns, used for the EDA counts and plots.
original_language: 28 languages, those with fewer than 10 films grouped into Other (leaving en, fr, es, zh, ja, de and Other) for the EDA counts.
Project structure
TMDB5000_Project/
  ml-project-2.ipynb        notebook: loading, EDA, cleaning, models, GUI
  requirements.txt
  tmdb_5000_movies.csv
  tmdb_5000_credits.csv     required by the loader, keep it next to the movies file
  outputs/                  created by the notebook
    model_comparison.csv
    test_predictions.csv
    best_revenue_model.joblib
Setup and running
pip install -r requirements.txt
jupyter notebook ml-project-2.ipynb
The first cell looks for tmdb_5000_movies.csv and tmdb_5000_credits.csv in the working directory or in a TMDB5000_Project subfolder, and stops with a FileNotFoundError if it finds neither. Keep both CSVs next to the notebook and start Jupyter from that folder.
Run the cells from top to bottom. The grid searches are the slow part (225 CART fits, then 24 CatBoost fits); expect a few minutes on a laptop.
The notebook creates outputs/ itself. The GUI in the last cell loads outputs/best_revenue_model.joblib, so the saving cell has to run before it.
The GUI is a Tkinter window, which ships with the standard Python installer. The markdown cell above it mentions app.py and Streamlit, but there is no app.py in this project: the GUI is the Tkinter code in the last cell.
Method
EDA. Revenue distribution before and after log1p (the raw distribution is unusable for a linear model), budget against revenue, runtime histogram, median revenue per release year, and a correlation heatmap. Budget is the only feature with a clear positive correlation to revenue; the rest are weak.

Features. The final models use six columns: budget, budget_missing, runtime, release_year, release_month, original_language. The 19 genre columns are EDA only. An earlier cell builds them on the whole dataset before the split, and the modelling section was rewritten afterwards to start from the six raw columns so that all encoding happens inside the training split.

Preprocessing. A ColumnTransformer inside each model pipeline: numeric features get median imputation with a missing indicator, then StandardScaler; original_language gets most-frequent imputation and OneHotEncoder(handle_unknown='ignore', min_frequency=5). It is fit on X_train only. The target is log1p(revenue), and predictions are converted back with expm1.

Split. 80/20 with random_state=42: 2,700 training rows, 676 test rows.

Models, in the order they appear:

1.
CatBoost Regressor: 400 iterations, depth 6, learning rate 0.05, RMSE loss, seed 42.
2.
Simple Linear Regression: budget only.
3.
Multiple Linear Regression: all six features.
4.
CART Decision Tree: scikit-learn defaults, seed 42.
5.
CART (tuned): grid search over max_depth {3, 5, 10, 15, None}, min_samples_split {2, 5, 10}, min_samples_leaf {1, 2, 4} with 5-fold CV. Best: depth 5, leaf 4, split 2.
6.
CatBoost (tuned): grid over depth {4, 6}, learning rate {0.03, 0.05}, iterations {300, 500} with 3-fold CV. Best: depth 6, rate 0.03, 300 iterations.
7.
K-Means: clustering on the transformed training features, k from 2 to 8, chosen by silhouette score. Best k = 2 (silhouette 0.654) with clusters of 2,582 and 118 films. It groups similar films; it does not predict revenue.
The CV RMSE column in the results is the best mean fold RMSE from each model's search, computed on training data only. The notebook keeps the model with the lowest CV RMSE.

Results
Metrics are on log1p(revenue). Lower MSE and RMSE are better, higher R² is better.

Model	CV RMSE	Test MSE	Test RMSE	Test R²
CART Regression (tuned)	1.6583	2.9493	1.7174	0.4366
CatBoost Regression (tuned)	1.6644	2.6595	1.6308	0.4920
CatBoost Regression	1.6779	2.8643	1.6924	0.4529
Multiple Linear Regression	1.8450	3.5774	1.8914	0.3167
Simple Linear Regression	1.8853	3.8301	1.9571	0.2684
CART Regression	2.2596	5.8017	2.4087	-0.1082
The six features explain between a quarter and a half of the variance in log revenue (test R² 0.27 to 0.49), so budget, runtime, release date and language set the scale of a film's revenue but do not decide it. The tuned CART tree has the best CV score and is the model the notebook saves, while the tuned CatBoost does better on the held-out set (RMSE 1.6308 against 1.7174, R² 0.492 against 0.437), which shows how much one 676-row test set can move the ranking. Errors are on the log scale, so an RMSE near 1.6 is a large multiplicative error rather than a dollar amount.

Limitations and what could be improved
Dropping films with revenue 0 removes 30% of the dataset, and those rows are not missing at random, so the model is trained on films whose box office was reported.
Budget is the strongest feature and 147 films have none; they get the median budget, which flattens exactly the films that are hardest to predict.
Cast, director, keywords, popularity and vote counts are in the data but not in the final models. Director and cast were only used for an EDA count.
Model selection used one 80/20 split and one shuffle seed, and the CV ranking and the test ranking disagree at the top. Repeated CV or a fixed holdout used once would make the choice more trustworthy.
The genre columns are built before the split. They are not used by the models, but they would leak if reused as features without moving that encoding inside the pipeline.
