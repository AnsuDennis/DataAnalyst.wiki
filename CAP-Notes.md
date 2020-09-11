data cleaning

key part of data cleaning is determining whether the data makes sense. It
also involves handling null or missing values.There are several possible solutions:

* Deletion: Dropping the observation containing the missing value
* Deletion when necessary: Not using the observation in analyses requiring a valid response for the missing item.
* Imputing a value: Imputation simply means replacing the missing values with an estimate, then analyzing the full data set as if the imputed values were actual observed values. 
* Randomly imputing a value: Random imputation
in theory reruns the analysis for all possible responses the subject might
have given to the question, weighted by the regression-based probability
of the subjective giving that response. Efficient algorithms have been
developed for doing multiple imputation.
