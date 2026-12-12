# dslr

dslr is a small data science project written in Python. It takes a dataset of Hogwarts students, each with a set of course scores, and tries to guess which Hogwarts house each student belongs to.

The project is split into two parts:

1. **Data analysis and visualization**: a set of scripts used to explore the dataset, compute statistics on it and display it in different ways, in order to understand which features are useful.
2. **Logistic regression**: a multi-class classifier, trained with gradient descent using the one-vs-all method, that predicts the house of each student from their scores.

The statistics and the logistic regression itself are implemented by hand, without relying on libraries that already provide them. NumPy is only used for array manipulation and Matplotlib only for drawing the plots.

## Installing dependencies

(Optional) Run `python -m venv venv` then `source venv/bin/activate` in order to create and activate a virtual environment.

Run `pip install -r requirements.txt` to install all dependencies.

## Data Visualization

### Describe

```
python describe.py [file to describe]
```

Displays statistics for every column of the file, similar to what the `describe` function of pandas does:

- **Count**: number of non-empty values in the column
- **Mean**: average of the values
- **Std**: standard deviation of the values
- **Min**: smallest value
- **25%**, **50%**, **75%**: the percentiles of the values (the 50% percentile is the median). When a percentile falls between two values, it is interpolated between them.
- **Max**: largest value

Columns that do not contain numbers (names, birthdays, etc.) show `N/A` instead of a value.

### Histogram

```
python histogram.py [file to make a histogram for]
```

Answers the question: which Hogwarts course has a homogeneous score distribution between all four houses?

It displays one histogram with the scores of each house overlaid in a different color. The course shown is Arithmancy, which, along with Care of Magical Creatures, has scores that are spread the same way no matter the house. A feature like this does not help to tell the houses apart.

Options:

- `-v`, `--verbose`: show the full error message if the file cannot be read.

### Scatter plot

```
python scatter_plot.py [file to make a scatter plot for]
```

Answers the question: which two features are similar?

It displays a scatter plot comparing the scores of Arithmancy and Care of Magical Creatures. The values of each feature are sorted before being plotted, so the plot compares how the two features are distributed rather than the scores of individual students. When two features have a similar distribution, the points form a straight line.

Options:

- `-v`, `--verbose`: show the full error message if the file cannot be read.

### Pair plot

```
python pair_plot.py [file to make a pair plot for]
```

Displays a matrix of plots comparing every numerical feature with every other one, with each house in a different color:

- Each plot outside of the diagonal is a scatter plot of one feature against another.
- Each plot on the diagonal is a histogram of a single feature, along with its name.

This view is used to decide which features to keep for the logistic regression: features that separate the houses well are kept, and features that are homogeneous between houses or that duplicate another feature are left out.

Drawing every plot can take a while, so two options are available:

- `-f`, `--fast`: do not draw the histograms on the diagonal (the feature names are still shown).
- `-v`, `--verbose`: print progress as each row of plots is drawn, and show the full error message if the file cannot be read.

## Logistic Regression

### How it works

Logistic regression is a method to predict a yes or no answer. For each student, it computes a weighted sum of their scores plus a bias, then passes the result through the sigmoid function, which turns it into a probability between 0 and 1.

Since there are four houses rather than two possible answers, the project uses the **one-vs-all** method: four separate classifiers are trained, one per house. Each one answers the question "does this student belong to this house or not?". To predict a student's house, all four classifiers are run, and the house with the highest probability is chosen.

The weights and bias of each classifier are found with **gradient descent**. They start at 0, and at each step:

1. The probabilities are computed for every student with the current weights and bias.
2. The error (loss) is measured with binary cross-entropy.
3. The gradients of the loss are computed, and the weights and bias are moved a small amount (the learning rate) in the direction that reduces the error.

The training runs for 10,000 steps with a learning rate of 0.001.

### Data preparation

Before training or predicting, the data goes through the same preparation:

1. **Feature selection**: only the course scores are kept. Potions and Care of Magical Creatures are also removed, since the visualization showed they do not help to tell the houses apart.
2. **Missing values**: empty scores are replaced by the mean of their column, so that no student has to be removed from the dataset.
3. **Normalization**: each feature is rescaled to be between 0 and 10. Without this, features with very large values would dominate the others and cause trouble with the sigmoid function.

### Training

```
python logreg_train.py [file to train from]
```

Trains the four classifiers on the given dataset and writes their weights and biases to a file.

Options:

- `-d`, `--destination`: the file to write the weights to. By default, they will be written to `weights.lgr`.
- `-v`, `--verbose`: print a message when the training is done for each house.

The weights file is a plain text file with one line per house, in the following format:

```
house name,bias,weight 1,weight 2,...
```

### Predicting

```
python logreg_predict.py [file to predict from] [weights file]
```

Uses the weights file created by the training to predict the house of every student in the given dataset, and writes the predictions to a file.

Options:

- `-d`, `--destination`: the file to write the predictions to. By default, they will be written to `houses.csv`.
- `-v`, `--verbose`: print a message when the prediction is done for each house, and show the full error message if the file cannot be read.

The predictions file has the following format:

```
Index,Hogwarts House
0,Gryffindor
1,Hufflepuff
2,Ravenclaw
...
```

### Results

With the default settings, the predictions are about 98% accurate.
