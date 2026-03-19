this was the project for the course: Data Computation </br>
dataset used: https://www.kaggle.com/datasets/uciml/forest-cover-type-dataset </br>
team members: Tibyan Ashraf @Eunoiaex, Maya Bastawy, Hana Amro, me </br>
my contribution was in the modeling and pca section
<h1>Forest Cover Type Prediction</h1>
This project performs a comprehensive data analysis and classification task on the "Forest Cover Type" dataset. The goal is to predict the predominant kind of tree cover (7 possible types) in 30 x 30 meter cells based on cartographic variables such as elevation, slope, and distance to hydrology. The project involves exploratory data analysis (EDA), data cleaning (including handling outliers via IQR clipping), and the development of a machine learning pipeline that includes Principal Component Analysis (PCA) for dimensionality reduction and a Support Vector Classifier (SVC) for final prediction.

<h2>Data</h2>
The analysis uses the covtype.csv dataset, which contains 581,012 observations and 55 features. The features include:

Numerical/Continuous: Elevation, Aspect, Slope, Horizontal/Vertical Distance to Hydrology, Roadways, and Fire Points, and Hillshade indices.

Binary/Categorical: Wilderness Area designations (4 columns) and Soil Type designations (40 columns).

Target: Cover_Type (integers 1 to 7).

<h2>Getting Started</h2>
The primary analysis is contained within the Jupyter Notebook Forest.ipynb. To rerun the analysis, ensure the dataset covtype.csv is in the same directory as the notebook and execute the cells sequentially.

<h3>Example:</h3>

<code>Python
#Load and run the pipeline
import pandas as pd
#(Ensure necessary classes like IQRClipper are defined)
pipeline.fit(X_train, y_train)
test_accuracy = pipeline.score(X_test, y_test)
print(f"Final Test Accuracy: {test_accuracy:.4f}")
</code>

<h2>Requirements:</h2>
To set up the analysis environment, follow these steps:

1.Install Python 3.8+

<h3>Install required libraries:</h3>
2.
<code>Bash
pip install pandas numpy matplotlib seaborn plotly scikit-learn
Run the notebook: Launch Jupyter Lab or Notebook and open Forest.ipynb.
</code>

<h3>Specific requirements include:</h3>

scikit-learn: For the ML pipeline, PCA, and SVC.

pandas: For data manipulation.

plotly & seaborn: For interactive and static visualizations.


<h2>Contributing</h2>
Contributions are welcome. Please ensure that any new code follows PEP 8 style conventions. New features or transformers (like the IQRClipper used here) should inherit from BaseEstimator and TransformerMixin to remain compatible with the Scikit-Learn pipeline.

<h2>Notes</h2>
Computational Intensity: Training the SVC on a dataset of ~580k rows can be very memory and time-intensive. The notebook may utilize subsets or specific parameters to manage this.

Feature Scaling: Continuous variables must be scaled (using StandardScaler) before being passed to PCA and SVC for optimal performance.


<h2>License</h2>
This project is licensed under the MIT License - see the LICENSE.md file for details.

<h2>Acknowledgments</h2>
how to write a scientific readme:
[into to the project: ](https://gist.github.com/danielecook/94272f387d3366070d2546e2eadefe57)
