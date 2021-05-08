`# View the min, 25%, 50%, 75%, max COLUMN_to_check values with Pandas describe`
`df.describe()['COLUMN_to_check']`

`# Bin edges that will be used to "cut" the data into groups`
`bin_edges = [ , , , , ] # Fill in this list with the five values you just found before`

`# Labels for the four COLUMN_to_check level groups`
`bin_names = [ 'High','Moderately High' ,'Medium' ,'Low' ] # Name each acidity level category`

`# Creates COLUMN-to_check_levels column`
`df['COLUMN-to_check_levels'] = pd.cut(df['COLUMN_to_check'], bin_edges, labels=bin_names)`

```Do wines with higher alcoholic content receive better ratings?
df.mean()['alcohol']
# get the median amount of alcohol content
df.mean()['alcohol']
10.491800831152842
df.describe()['alcohol']
count    6497.000000
mean       10.491801
std         1.192712
min         8.000000
25%         9.500000
50%        10.300000
75%        11.300000
max        14.900000
Name: alcohol, dtype: float64
# select samples with alcohol content less than the median
low_alcohol =  df.query('alcohol < 10.3')
​
# select samples with alcohol content greater than or equal to the median
high_alcohol = df.query('alcohol  >= 10.3')
​
# ensure these queries included each sample exactly once
num_samples = df.shape[0]
num_samples == low_alcohol['quality'].count() + high_alcohol['quality'].count() # should be True
True
# get mean quality rating for the low alcohol and high alcohol groups
low_alcohol.mean()['quality']
5.475920679886686
high_alcohol.mean()['quality']
6.1460843373493974```