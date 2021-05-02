`#Check df dimensions`

`df.shape`

`#Check head`

`df.head(10)`

`#Check tail`

`df.tail(10)`

`#Check column types`

`df.dtypes`

`#Deep dive specific column`

`type(df['COLUMN_NAME'][0])`

`#Check unique values`

`df.nunique()`

`#Check for duplis`

`sum(df.duplicated())`

`#Check for NaN``

`df.info()`

`df.isna().sum()`