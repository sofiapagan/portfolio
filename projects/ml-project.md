# Can we group wines by their chemical profiles?

## The business question
Can two chemical measurements help us group similar wines?

## The data
I used 176 Italian wine samples and focused on their phenol and flavonoid levels.

## What I did
I put both measurements on the same scale, compared different numbers of groups, and used K-means to group the wines.

## What I found
Three groups made sense. The groups generally had low, intermediate, or high levels of both measurements, with some overlap.

## Why it matters
Grouping wines by these measurements makes it easier to see which samples have similar chemical profiles.

## Tools
Python, pandas, scikit-learn, Matplotlib, and Seaborn.

[See my full notebook](https://github.com/sofiapagan/portfolio/blob/main/projects/Assignment2Complete.ipynb)
