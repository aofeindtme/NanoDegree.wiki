`# View the min, 25%, 50%, 75%, max COLUMN_to_check values with Pandas describe`
`df.describe()['COLUMN_to_check']`

`# Bin edges that will be used to "cut" the data into groups`
`bin_edges = [ , , , , ] # Fill in this list with the five values you just found before`

`# Labels for the four COLUMN_to_check level groups`
`bin_names = [ 'High','Moderately High' ,'Medium' ,'Low' ] # Name each acidity level category`

`# Creates COLUMN-to_check_levels column`
`df['COLUMN-to_check_levels'] = pd.cut(df['COLUMN_to_check'], bin_edges, labels=bin_names)`