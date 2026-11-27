# My-pandas-program
#Data Analysis project
import pandas as pd
Data={'S/N':[1,2,3,4,5,6],

'Name':['yusuf Nasir','jamilu yusuf','Nafiu Alhassan','kabiru sani','musa isah','Nasiru sani'],

'Score':[40,20,60,70,45,90],
'Grade':['E','F','B','A','D','A']
}
df=pdDataFrame (Data)
print(df)
#print the statistical parameters
print('mean',df['Score']pd.mean())
print ('mode',df['Score']pd.mode())
print('standard deviation',df['Score']pd.std())
print('the maximum score',df['Score']pd.max())
print ('meadian',df['Score']pd.meadian())
