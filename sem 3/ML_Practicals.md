# Machine Learning Practicals

## Index

| Practical | Exercises |
| --- | --- |
| 1 | [Data cleaning](#ml-1a) · [Exploration and visualization](#ml-1b) · [Encoding and binarization](#ml-1c) |
| 2 | [FIND-S](#ml-2) |
| 3 | [Simple linear regression](#ml-3a) · [Multiple linear regression](#ml-3b) · [Regularized linear models](#ml-3c) |
| 4 | [Logistic regression](#ml-4a) · [k-nearest neighbors](#ml-4b) · [Decision tree](#ml-4c) · [Support vector machine aim](#ml-4d) |
| 5 | [Naive Bayes](#ml-5a) · [Hidden Markov models](#ml-5b) |
| 6 | [Bayesian linear regression](#ml-6) |

In GitHub’s rendered view, use the copy icon at the top right of a code block.

<details>
<summary>Original journal index</summary>

```text
SrNo. Name of the Practical’s Date Sign
1 Data Pre-processing and Exploration
a. Load a CSV dataset. Handle missing values, inconsistent
formatting, and outliers.

b. Load a dataset, calculate descriptive summary statistics,
create visualizations using different graphs, and identify
potential features and target variables

c. Create or Explore datasets to use all pre-processing
routines like label encoding, scaling, and binarization.

2 Testing Hypothesis
a. Implement and demonstrate the FIND-S algorithm for
finding the most specific hypothesis based on a given set of
training data samples. Read the training data from a. CSV
file and generate the final specific hypothesis.

3 Linear Models
a. Simple Linear Regression Fit a linear regression model on
a dataset. Interpret coefficients, make predictions, and
evaluate performance using metrics like R-squared and
MSE

b. Multiple Linear Regression Extend linear regression to
multiple features. Handle feature selection and potential
multicollinearity.

c. Regularized Linear Models (Ridge, Lasso, ElasticNet)
Implement regression variants like LASSO and Ridge on
any generated dataset.

4 Discriminative Models
a. Logistic Regression Perform binary classification using
logistic regression. Calculate accuracy, precision, recall, and
understand the ROC curve.

b. Implement and demonstrate k-nearest Neighbor
algorithm. Read the training data from a .CSV file and build
the model to classify a test sample. Print both correct and
wrong predictions.

c. Build a decision tree classifier or regressor. Control
hyperparameters like tree depth to avoid overfitting.
Visualize the tree.

d. Implement a Support Vector Machine for any relevant
dataset.

5 Generative Models
a. Implement and demonstrate the working of a Naive
Bayesian classifier using a sample data set. Build the model
to classify a test sample.

b. Implement Hidden Markov Models using hmmlearn
6 Probabilistic Models
a. Implement Bayesian Linear Regression to explore prior
and posterior distribution.
```

</details>

## Practical 1: Data Processing and Exploration

<a name="ml-1a"></a>

### Aim(a): Load a CSV dataset. Handles missing values, inconsistent formatting, and outliers

#### i. Reading data set using python

```python
import pandas as pd
print("Saad Shaikh 3301")
df=pd.read_csv("/content/SampleData.csv")
print(df)
print("Saad Shaikh 3301")
```

![Screenshot from PDF page 3](assets/ml/page-03-01.png)

#### ii. Handling missing values

```python
print("Saad Shaikh 3301")
print(df["Name"])
print(df["Name"].isnull())
df.fillna("null",inplace=True)
print(df["Name"])
print(df["Name"].isnull())
df["Name"]=df["Name"].str.replace("null","Tanzila")
print(df["Name"])
print("Saad Shaikh 3301")
```

![Screenshot from PDF page 3](assets/ml/page-03-02.png)

![Screenshot from PDF page 3](assets/ml/page-03-03.jpg)

#### iii. Standardizing Text data

##### a. Convert to Lowercase or Uppercase

```python
print("Saad Shaikh 3301")
df["Name"]=df["Name"].str.upper()
print(df["Name"])
df["Name"]=df["Name"].str.lower()
print(df["Name"])
print("Saad Shaikh 3301")
```

![Screenshot from PDF page 4](assets/ml/page-04-01.png)

##### b. Remove Leading/Trailing Whitespaces Fixes issues with extra spaces

```python
print("Saad Shaikh 3301")
df["Name"]=df["Name"].str.strip()
print(df["Name"])
print("Saad Shaikh 3301")
```

![Screenshot from PDF page 4](assets/ml/page-04-02.png)

#### iv. Handling Outliers

```python
print("Saad Shaikh 3301")
import pandas as pd
import numpy as np
data={'Value':[10,12,15,149,13,12,140,11,12,14,10]}
df=pd.DataFrame(data)
Q1=df['Value'].quantile(0.25)
Q3=df['Value'].quantile(0.75)
IQR=Q3-Q1
lower_bound=Q1-1.5*IQR
upper_bound=Q3+1.5*IQR
outliers=df[(df['Value']<lower_bound) | (df['Value']>upper_bound)]
print(outliers)
print("Saad Shaikh 3301")
```

![Screenshot from PDF page 5](assets/ml/page-05-01.png)

#### v. Finding Outliers in the SampleData.csv file

```python
print("Saad Shaikh 3301")
import pandas as pd
import numpy as np
df=pd.read_csv("/content/SampleData.csv")
data=df[' Age']
dataInt=data.astype(int)
datatolist=dataInt.tolist()
print(datatolist)
Q1=dataInt.quantile(0.25)
Q3=dataInt.quantile(0.75)
IQR=Q3-Q1
lower_bound=Q1-1.5*IQR
upper_bound=Q3+1.5*IQR
outliers=df[(df[' Age']<lower_bound) | (df[' Age']>upper_bound)]
print(outliers)
print("Saad Shaikh 3301")
```

![Screenshot from PDF page 5](assets/ml/page-05-02.png)

<a name="ml-1b"></a>

### Aim(b): Load a dataset, calculate description summary statistics, create visualizations using different graphs, and identify potential features and target variables.

#### i. Load a dataset

```python
print("Saad Shaikh 3301")
import pandas as pd
df=pd.read_csv("train.csv")
print(df)
print("Saad Shaikh 3301")
```

![Screenshot from PDF page 6](assets/ml/page-06-01.png)

#### ii. Calculate descriptive Summary Statistics and Additional Summary Statistics for all columns, including non-numeric

```python
print("Saad Shaikh 3301")
print(df.describe(include='all'))
print("Saad Shaikh 3301")
```

![Screenshot from PDF page 7](assets/ml/page-07-01.png)

#### iii. Identify potential features and target variables

```python
print("Saad Shaikh 3301")
x=df.drop('Survived',axis=1)
y=df['Survived']
print("Features :\n",x)
print("Target :\n",y)
print("Saad Shaikh 3301")
```

![Screenshot from PDF page 8](assets/ml/page-08-01.png)

#### iv. Create visualization using different graphs

##### a. Histogram

```python
print("Saad Shaikh 3301")
import matplotlib.pyplot as plt
df.hist()
plt.show()
print("Saad Shaikh 3301")
```

![Screenshot from PDF page 9](assets/ml/page-09-01.png)

##### b. Column Chart

```python
import matplotlib.pyplot as plt
df.plot.bar()
plt.bar(df[' Age'],df['Pclass'])
plt.xlabel(' Age')
plt.ylabel('Pclass')
plt.title('Saad Shaikh 3301')
plt.show()
print("Saad Shaikh 3301")
```

![Screenshot from PDF page 9](assets/ml/page-09-02.png)

```python
plt.scatter(df['Pclass'],df[' Age'])
plt.title('Saad Shaikh 3301')
plt.xlabel('Pclass')
plt.ylabel(' Age')
plt.show()
print("Saad Shaikh 3301")
```

![Screenshot from PDF page 10](assets/ml/page-10-01.png)

```python
import seaborn as sns
import matplotlib.pyplot as plt
sns.boxplot(x='Pclass',y=' Age',data=df)
plt.title('Saad Shaikh 3301')
plt.show()
print("Saad Shaikh 3301")
```

![Screenshot from PDF page 10](assets/ml/page-10-02.png)

<a name="ml-1c"></a>

### Aim(c): Create or Explore datasets to use all pre-processing routines like label encoding, scaling and binarization

#### i. Label Encoding in Python

```python
print('Saad Shaikh 3301')
import numpy as np
import pandas as pd
df=pd.read_csv('iris.csv')
print(df['species'].unique())
print('Saad Shaikh 3301')
```

![Screenshot from PDF page 11](assets/ml/page-11-01.png)

#### ii.Label Encoding with Label Encoder

```python
print('Saad Shaikh 3301')
from sklearn import preprocessing
label_encoder = preprocessing.LabelEncoder()
df['species']= label_encoder.fit_transform(df['species'])
print(df['species'].unique())
print('Saad Shaikh 3301')
```

![Screenshot from PDF page 11](assets/ml/page-11-02.png)

#### iii. Binarization

```python
print('Saad Shaikh 3301')
import pandas as pd
from sklearn.preprocessing import Binarizer
from sklearn.datasets import load_iris
data=load_iris(as_frame=True)
df=data.frame
print(df['sepal length (cm)'])
print('Saad Shaikh 3301')
```

![Screenshot from PDF page 11](assets/ml/page-11-03.png)

#### iv. After applying Binarization

```python
print('Saad Shaikh 3301')
binarizer=Binarizer(threshold=5)
df['sepal length (cm)']=binarizer.fit_transform(df[['sepal length (cm)']])
print(df['sepal length (cm)'])
print('Saad Shaikh 3301')
```

![Screenshot from PDF page 12](assets/ml/page-12-01.png)

## Practical 2: Testing Hypothesis

<a name="ml-2"></a>

### Aim: Implement and demonstrate the FIND-S algorithm for finding the most specific hypothesis based on a given set of training data samples. Read the training data from a. CSV file and generate the final specific hypothesis. (Create your dataset)

#### Code:

```python
import csv
# Number of attributes
num_attributes = 6
a = []
print("Saad Shaikh 3301")
print("\n The given training data set \n")
# Reading the training data
with open('finds.csv', 'r') as csvfile:
    reader = csv.reader(csvfile)
    for row in reader:
        a.append(row)
        print(row)
# Initializing the hypothesis
print("\n The initial value of hypothesis: ")
hypothesis = ['0'] * num_attributes
print(hypothesis)
# Implementing the Find-S algorithm
print("\n Find S: Finding a maximally specific hypothesis\n")
for i in range(1, len(a)):  # Skip the header row (index 0)
    if a[i][num_attributes] == 'Yes':  # Check for positive instance
        for j in range(num_attributes):
            if hypothesis[j] == '0':  # If hypothesis is not yet set
                hypothesis[j] = a[i][j]
            elif a[i][j] != hypothesis[j]:  # Generalize if values differ
                hypothesis[j] = '?'
        print(f" For Training instance No:{i} the hypothesis is {hypothesis}")
# Final hypothesis
print("\n The Maximally Specific Hypothesis for a given Training Examples: \n")
print(hypothesis)
print("Saad Shaikh 3301")
```

#### Output:

![Screenshot from PDF page 14](assets/ml/page-14-02.png)

## Practical 3: Linear Models

<a name="ml-3a"></a>

### Aim(a): Simple Linear Regression Fit a linear regression model on a dataset. Interpret coefficients, make predictions, and evaluate performance using metrics like R-squared and MSE.

#### Code:

```python
import matplotlib.pyplot as plt
from scipy import stats
x=[5,7,8,7,2,17,2,9,4,11,12,9,6]
y=[99,86,87,88,111,86,103,87,94,78,77,85,86]
slope, intercept, r, p, std_err = stats.linregress(x,y)
def myfunc(x):
    return slope * x + intercept
mymodel = list(map(myfunc, x))
print("Saad Shaikh 3301")
plt.scatter(x,y)
plt.plot(x, mymodel)
plt.title("Saad Shaikh 3301")
plt.xlabel("x")
plt.ylabel("y")
plt.show()
```

#### Output:

![Screenshot from PDF page 15](assets/ml/page-15-02.png)

<a name="ml-3b"></a>

### Aim(b): Multiple Linear Regression Extend linear regression to multiple features. Handle feature selection and potential multicollinearity.

#### Code:

```python
import random
from sklearn.linear_model import LinearRegression
print("Saad Shaikh 3301")
feature_set=[]
target=[]
rows=200
limit=2000
count=0
for i in range (0,rows):
  x=random.randint(0,limit)
  y=random.randint(0,limit)
  z=random.randint(0,limit)
  feature_set.append([x,y,z])
  g=7*x+8*y+9*z
  target.append(g)
  count=count+1
print("Total Count=",count)
print("Feature Set:")
print(feature_set)
print("Targe Set:")
print(target)
model=LinearRegression()
model.fit(feature_set,target)
Test_Data=[[3,5,6]]
prediction=model.predict(Test_Data)
print('Prediction:'+str(prediction)+'\t'+ 'Coefficient:'+str(model.coef_))
print("Saad Shaikh 3301")
```

#### Output:

![Screenshot from PDF page 16](assets/ml/page-16-02.png)

<a name="ml-3c"></a>

### Aim(c): Regularized Linear Models (Ridge, Lasso, ElasticNet). Implement regression variants like LASSO and Ridge on any generated dataset.Regularized Linear Models(Ridge, Lasso, ElasticNet)

#### Code:

```python
import numpy as np
import pandas as pd
from sklearn.linear_model import Ridge, Lasso
from sklearn.model_selection import train_test_split
from sklearn.metrics import mean_squared_error
# Step 1: Create the dataset
data = {
'SquareFootage': [1500, 2000, 2500, 3000],
'Bedrooms': [3, 4, 4, 5],
' AgeofHouse': [20, 15, 10, 5],
'price': [300000, 400000, 500000, 600000]
}
df = pd.DataFrame(data)
print("Saad Shaikh 3301")
print("=================================================")
print(df)
# Step 2: Define features (X)and target (Y)
x = df[['SquareFootage','Bedrooms',' AgeofHouse']]
y = df['price']
# Step 3: Split the data into training and testing sets
x_train, x_test, y_train, y_test = train_test_split(x, y, test_size=0.2, random_state=42)
# Step 4: Apply Ridge Regression
ridge = Ridge(alpha=1.0) # alpha is the regularization strength (入)
ridge.fit(x_train, y_train)
ridge_predictions = ridge.predict(x_test)
# Step 5: Apply Lasso Regression
lasso = Lasso(alpha=1.0) # alpha is the regularization strength (入)
lasso.fit(x_train, y_train)
lasso_predictions = lasso.predict(x_test)
# Step 6:Evaluate the models
ridge_mse = mean_squared_error(y_test, ridge_predictions)
lasso_mse = mean_squared_error(y_test, lasso_predictions)
# Print results
print("Ridge Regression Coefficients:", ridge.coef_)
print("Lasso Regression Coefficients:", lasso.coef_)
print("Ridge Regression MSE:", ridge_mse)
print("Lasso Regression MSE:",lasso_mse)
print("Saad Shaikh 3301")
```

#### Output:

![Screenshot from PDF page 18](assets/ml/page-18-02.png)

## Practical 4: Discriminative Models

<a name="ml-4a"></a>

### Aim(a): Logistic Regression: For a give a set of training data examples stored in a .CSV file implement Logistic Regression algorithm.

#### Code:

```python
print("Saad Shaikh 3301")
import pandas as pd
dataset = pd.read_csv("/content/diabetes.csv")
print(dataset.head())
x = dataset.iloc[:, [0, 1, 2, 3, 4, 5, 6, 7]].values
y = dataset.iloc[:, [-1]].values
from sklearn.model_selection import train_test_split
x_train, x_test, y_train, y_test = train_test_split(x, y, test_size=0.2, random_state=40)
from sklearn.preprocessing import StandardScaler
sc = StandardScaler()
x_train = sc.fit_transform(x_train)
x_test = sc.transform(x_test)
from sklearn.linear_model import LogisticRegression
classifier = LogisticRegression()
classifier.fit(x_train, y_train)
y_pred = classifier.predict(x_test)
from sklearn.metrics import confusion_matrix, accuracy_score
cm = confusion_matrix(y_test, y_pred)
print("Confusion Matrix :\n ", cm)
print(" Accuracy :", accuracy_score(y_test, y_pred))
print("Saad Shaikh 3301")
```

#### Output:

![Screenshot from PDF page 19](assets/ml/page-19-02.png)

#### DataSet:

![Screenshot from PDF page 20](assets/ml/page-20-02.png)

<a name="ml-4b"></a>

### Aim(b): Implement and demonstrate k-nearest Neighbor algorithm.Read the training data from a .CSV file and build the model to classify a test sample. Print both correct and wrong predictions.

#### Code:

```python
import matplotlib.pyplot as plt
from sklearn.neighbors import KNeighborsClassifier
x=[4,5,10,4,3,11,14,8,10,12]
y=[21,19,24,17,16,25,24,22,21,21]
classes=[0,0,1,0,0,1,1,0,1,1]
plt.scatter(x,y,c=classes)
plt.title("Saad Shaikh 3301")
plt.show()
data=list(zip(x,y))
print(data)
model=KNeighborsClassifier(n_neighbors=1)
model.fit(data,classes)
new_x=8
new_y=21
new_point=[(new_x,new_y)]
prediction=model.predict(new_point)
plt.scatter(x+[new_x],y+[new_y],c=classes+[prediction[0]])
plt.text(x=new_x+1.7,y=new_y-0.7,s=f"new_point,class:{prediction[0]}")
plt.title("Saad Shaikh 3301")
plt.show()
model=KNeighborsClassifier(n_neighbors=5)
model.fit(data,classes)
new_x=8
new_y=21
new_point=[(new_x,new_y)]
prediction=model.predict(new_point)
plt.scatter(x+[new_x],y+[new_y],c=classes+[prediction[0]])
plt.text(x=new_x+1.7,y=new_y-0.7,s=f"new_point,class:{prediction[0]}")
plt.title("Saad Shaikh 3301")
plt.show()
```

#### Output:

![Screenshot from PDF page 22](assets/ml/page-22-02.png)

![Screenshot from PDF page 22](assets/ml/page-22-04.png)

![Screenshot from PDF page 22](assets/ml/page-22-06.png)

<a name="ml-4c"></a>

### Aim(c): Build a decision tree classifier or regressor. Control hyperparameters like tree depth to avoid overfitting. Visualize the tree.

#### Code:

```python
import pandas as pd
data = pd.read_csv('/content/iris (1).csv')
print("Saad Shaikh 3301")
print(data)
X = data.drop('species', axis=1)
y = data['species']
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
from sklearn.tree import DecisionTreeClassifier, plot_tree
clf = DecisionTreeClassifier()
clf.fit(X_train, y_train)
y_pred = clf.predict(X_test)
from sklearn.metrics import accuracy_score
accuracy = accuracy_score(y_test, y_pred)
print(" Accuracy:", accuracy)
import matplotlib.pyplot as plt
plt.figure(figsize=(10, 10))
plot_tree(clf, filled=True, feature_names=X.columns)
plt.title("Saad Shaikh 3301")
plt.show()
```

#### Output:

![Screenshot from PDF page 23](assets/ml/page-23-02.png)

![Screenshot from PDF page 24](assets/ml/page-24-02.png)

<a name="ml-4d"></a>

### Aim(d): Implement a Support Vector Machine for any relevant dataset.

#### Code:

```python
import pandas as pd
data = pd.read_csv('/content/iris (1).csv')
print("Saad Shaikh 3301")
print(data)
X = data.drop('species', axis=1)
y = data['species']
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
from sklearn.tree import DecisionTreeClassifier, plot_tree
clf = DecisionTreeClassifier()
clf.fit(X_train, y_train)
y_pred = clf.predict(X_test)
from sklearn.metrics import accuracy_score
accuracy = accuracy_score(y_test, y_pred)
print(" Accuracy:", accuracy)
import matplotlib.pyplot as plt
plt.figure(figsize=(10, 10))
plot_tree(clf, filled=True, feature_names=X.columns)
plt.title("Saad Shaikh 3301")
plt.show()
```

#### Output:

![Screenshot from PDF page 25](assets/ml/page-25-02.png)

![Screenshot from PDF page 26](assets/ml/page-26-02.png)

## Practical 5: Generative Models

<a name="ml-5a"></a>

### Aim(a): Implement and demonstrate the working of a Naive Bayesian classifier using a sample data set. Build the model to classify a test sample.

#### Code:

```python
import pandas as pd
from pgmpy.estimators import MaximumLikelihoodEstimator
from pgmpy.models import BayesianModel
from pgmpy.inference import VariableElimination
print("Saad Shaikh 3301")
data = pd.read_csv('ds4.csv')
heart_disease = pd.DataFrame(data)
print(heart_disease)
model=BayesianModel([('age','Lifestyle'),('Gender','Lifestyle'),('Family','heartdisease'),('diet','cholestrol'),('Lifestyle','diet'),('cholestrol','heartdisease'),('diet','cholestrol')])
model.fit(heart_disease,estimator=MaximumLikelihoodEstimator)
HeartDisease_infer = VariableElimination(model)
print('For Age enter SuperSeniorCitizen:0, SeniorCitizen:1, MiddleAged:2, Youth:3, Teen:4')
print('For Gender Enter Male:0, Female:1')
print('For Family History Enter yes:1, No:0')
print('For diet Enter High:0, Medium:1')
print('For LifeStyle Enter Athlete:0, Active:1, Moderate:2, Sedentary:3')
print('For cholesterol Enter High:0, BorderLine:1, Normal:2')
q=HeartDisease_infer.query(variables=['heartdisease'],
                           evidence={'age':int(input('Enter Age: ')),
                                    'Gender':int(input('Enter Gender: ')),
                                     'Family':int(input('Enter Family History: ')),
                                     'diet':int(input('Enter Diet: ')),
                                     'Lifestyle':int(input('Enter Lifestyle: ')),
                                     'cholestrol':int(input('Enter Cholestrol '))})
print(q)
print("Saad Shaikh 3301")
```

#### Output:

![Screenshot from PDF page 28](assets/ml/page-28-02.png)

![Screenshot from PDF page 28](assets/ml/page-28-04.png)

<a name="ml-5b"></a>

### Aim(b): Implement Hidden Markov Models using hmmlearn

#### Code:

```python
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from hmmlearn import hmm
print("Saad Shaikh 3301")
# Define the state space
states = ["Sunny", "Rainy"]
n_states = len(states)
print('Number of hidden states :',n_states)
# Define the observation space
observations = ["Dry", "Wet"]
n_observations = len(observations)
print('Number of observations :',n_observations)
# Define the initial state distribution
state_probability = np.array([0.6, 0.4])
print("State probability: ", state_probability)
# Define the state transition probabilities
transition_probability = np.array([[0.7, 0.3],[0.3, 0.7]])
print("\nTransition probability:\n", transition_probability)
# Define the observation likelihoods
emission_probability= np.array([[0.9, 0.1],[0.2, 0.8]])
print("\nEmission probability:\n", emission_probability)
#Create an instance of the HMM model and Set the model parameters
model = hmm.CategoricalHMM(n_components=n_states)
model.startprob_ = state_probability
model.transmat_ = transition_probability
model.emissionprob_ = emission_probability
# Define an observation sequence
# Define the sequence of observations
observations_sequence = np.array([0, 1, 0, 1, 0, 0]).reshape(-1, 1)
observations_sequence
# Predict the most likely sequence of hidden states
hidden_states = model.predict(observations_sequence)
print("Most likely hidden states:", hidden_states)
# Decode the observation sequence
log_probability, hidden_states = model.decode(observations_sequence,lengths =
len(observations_sequence),algorithm ='viterbi' )
print('Log Probability :',log_probability)
print("Most likely hidden states:", hidden_states)
print("Saad Shaikh 3301")
# Plot the results
sns.set_style("whitegrid")
plt.plot(hidden_states, '-o', label="Hidden State")
plt.xlabel('Time step')
plt.ylabel('Most Likely Hidden State')
plt.title("Sunny or Rainy")
plt.legend()
plt.show()
```

#### Output:

![Screenshot from PDF page 30](assets/ml/page-30-02.png)

## Practical 6: Probabilistic Models

<a name="ml-6"></a>

### Aim(a): Implement Bayesian Linear Regression to explore prior and posterior distribution.

#### Code:

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import multivariate_normal
print('Saad Shaikh 3301')
# Generate synthetic data
np.random.seed(42)
x = np.linspace(-5, 5, 50)
y_true = 2 * x + 1
noise = np.random.normal(0, 2, size=x.shape)
y = y_true + noise
# Define Bayesian Linear Regression functions
def prior_distribution(mean, covariance):
    """Plot the prior distribution."""
    w0, w1 = np.mgrid[-5:5:.1, -5:5:.1]
    pos = np.dstack((w0, w1))
    prior = multivariate_normal(mean, covariance)
    plt.contourf(w0, w1, prior.pdf(pos), cmap="Blues")
    plt.title("Prior Distribution")
    plt.xlabel("w0")
    plt.ylabel("w1")
    plt.colorbar(label="Density")
    plt.show()
# Bayesian update
def posterior_distribution(x, y, prior_mean, prior_cov, likelihood_var):
    """Calculate and plot the posterior distribution."""
    # Design matrix
    X = np.vstack([np.ones_like(x), x]).T

    # Compute posterior covariance and mean
    posterior_cov = np.linalg.inv(
        np.linalg.inv(prior_cov) + (1 / likelihood_var) * X.T @ X
    )
    posterior_mean = posterior_cov @ (
        np.linalg.inv(prior_cov) @ prior_mean + (1 / likelihood_var) * X.T @ y
    )
    w0, w1 = np.mgrid[-5:5:.1, -5:5:.1]
    pos = np.dstack((w0, w1))
    posterior = multivariate_normal(posterior_mean, posterior_cov)

    plt.contourf(w0, w1, posterior.pdf(pos), cmap="Reds")
    plt.title("Posterior Distribution")
    plt.xlabel("w0")
    plt.ylabel("w1")
    plt.colorbar(label="Density")
    plt.show()
    return posterior_mean, posterior_cov
# Prediction using posterior
def predict(x_test, posterior_mean, posterior_cov, likelihood_var):
    """Predict output and plot posterior predictive distribution."""
    X_test = np.vstack([np.ones_like(x_test), x_test]).T
    y_mean = X_test @ posterior_mean
    y_var = np.sum(X_test @ posterior_cov * X_test, axis=1) + likelihood_var
    y_std = np.sqrt(y_var)
    plt.figure(figsize=(8, 6))
    plt.plot(x, y, "o", label="Observed Data")
    plt.plot(x_test, y_mean, label="Predictive Mean", color="red")
    plt.fill_between(
        x_test, y_mean - 2 * y_std, y_mean + 2 * y_std, color="pink", alpha=0.5, label="95% CI"
    )
    plt.legend()
    plt.title("Posterior Predictive Distribution")
    plt.show()
# Define prior parameters
prior_mean = np.array([0, 0])
prior_cov = np.array([[1, 0], [0, 1]])
likelihood_var = 4
# Plot prior\prior_distribution(prior_mean, prior_cov)
# Compute and plot posterior
posterior_mean, posterior_cov = posterior_distribution(
    x, y, prior_mean, prior_cov, likelihood_var
)
# Predict on new data
x_test = np.linspace(-6, 6, 100)
predict(x_test, posterior_mean, posterior_cov, likelihood_var)
print('Saad Shaikh 3301')
```

#### Output:

![Screenshot from PDF page 33](assets/ml/page-33-01.png)

![Screenshot from PDF page 33](assets/ml/page-33-02.jpg)
