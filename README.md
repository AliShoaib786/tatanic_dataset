# tatanic_dataset
complete  analysis on  data set of tatanic   






# import numpy as np
# import pandas as pd
# import seaborn as sns
# import matplotlib.pyplot as plt
#
# pf=pd.read_csv('train.csv')

# ======================  this is univarient analysis  in the colum of age  ========================
# print(pf.info())
# print(pf['Age'].describe())
# print('find the skew  :',pf['Age'].skew())
#
# pf['Age'].plot(kind='box')
#
# # =============================   outlier  ========================
#
# print(pf[pf['Age']>65])
#
# # =======================  missing value  =====================
# print('that show the persentage  :',pf['Age'].isnull().sum()/len(pf['Age']))
#
# plt.show()



# ======================  this univarient analysis on behaf on the fare columns ==========

# import numpy as np
# import pandas as pd
# import seaborn as sns
# import matplotlib.pyplot as plt

# pf=pd.read_csv('train.csv')
# print(pf.info())
# # ============================  describe()  =========================
# print(pf['Fare'].describe())
#
# # ===========================  visual  ==============================
# # pf['Age'].plot(kind='hist')
#
# # ===========================   skew()  ====================
#
# print('find the skew of the fare  :',pf['Fare'].skew())
#
# print(pf[pf['Fare']>250])
#
# # ====================  find  the mssing values of fare   =================
#
# print('find the missing values =',pf['Fare'].isnull().sum())
#
# # =====================  that show the outlier  ============================
#
# pf['Fare'].plot(kind='box')
#
# plt.show()





# =============  univariante analysis on the catagorial colum  of survived in tatanic  ======================

# import numpy as np
# import pandas as pd
# import seaborn as sns
# import matplotlib.pyplot as plt
#
#
# # pf=pd.read_csv('train.csv')
# print(pf['Survived'].isnull().sum())
# # print(pf['Survived'].value_counts().plot(kind='bar'))
# print(pf['Survived'].value_counts().plot(kind='pie',autopct='%0.1f%%'))
# # pf['Survived'].plot(kind='bar')
# plt.show()



# ===================  univariente analyisis on categorial colum  on pclass  =====

# import numpy as np
# import pandas as pd
# import seaborn as sns
# import matplotlib.pyplot as plt
#
#
# pf=pd.read_csv('train.csv')
# print(pf.info())
#
# print(pf['Pclass'].value_counts().plot(kind='pie',autopct='%1.f%%'))
# plt.show()




# ===================  univariente analyisis on categorial colum  on sex  =====

# import numpy as np
# import pandas as pd
# import seaborn as sns
# import matplotlib.pyplot as plt
#
#
# pf=pd.read_csv('train.csv')
# print(pf.info())
# print(pf['Sex'].value_counts())
# print(pf['Sex'].value_counts().plot(kind='pie',autopct='%1.f%%'))
# print(pf['Sex'].isnull().sum())
# plt.show()





# # ===================  univariente analyisis on categorial colum  on sibsp  mean sibling  =====

# import numpy as np
# import pandas as pd
# import seaborn as sns
# import matplotlib.pyplot as plt
#
#
# pf=pd.read_csv('train.csv')
# print(pf.info())
# print(pf['SibSp'].value_counts())
# print(pf['SibSp'].value_counts().plot(kind='pie',autopct='%1.f%%'))
# print('that find the value of the null  =',pf['Sex'].isnull().sum())
# plt.show()




# ===================  univariente analyisis on categorial colum  on Parch  mean parent ky sath child kitne haaa  ====


# import numpy as np
# import pandas as pd
# import seaborn as sns
# import matplotlib.pyplot as plt
#
#
# pf=pd.read_csv('train.csv')
# print(pf.info())
# print(pf['Parch'].value_counts())
# print(pf['Parch'].value_counts().plot(kind='pie',autopct='%1.f%%'))
# print('that find the value of the null  =',pf['Parch'].isnull().sum())
#
# plt.show()





# ===================  univariente analyisis on categorial colum  on embarked  ais ka matlab haa app kon sy station sy app jaray haa  ====

#
# import numpy as np
# import pandas as pd
# import seaborn as sns
# import matplotlib.pyplot as plt
#
#
# pf=pd.read_csv('train.csv')
# print(pf.info())
# print(pf['Embarked'].value_counts())
# print(pf['Embarked'].value_counts().plot(kind='pie',autopct='%1.f%%'))
# # print(pf['Embarked'].fillna(0))
# pf['Embarked'] = pf['Embarked'].fillna(0)
#
# print('that find the value of the null  =',pf['Embarked'].isnull().sum())
#
# plt.show()



# ===================  bivariant analysis  between two columns one is survived and onther is Pclass  ===========




# import numpy as np
# import pandas as pd
# import seaborn as sns
# import matplotlib.pyplot as plt
#
#
# pf=pd.read_csv('train.csv')
# print(pf.info())
#
# print(pd.crosstab(pf['Survived'],pf['Pclass'],normalize="columns")*100)
# sns.heatmap(pd.crosstab(pf['Survived'],pf['Pclass'],normalize="columns")*100)
# plt.show()







# ===================  bivariant analysis  between two columns one is survived and onther is sex  ===========



# import numpy as np
# import pandas as pd
# import seaborn as sns
# import matplotlib.pyplot as plt
#
#
# pf=pd.read_csv('train.csv')
# print(pf.info())
#
# print(pd.crosstab(pf['Survived'],pf['Sex'],normalize="columns")*100)





# ===================  bivariant analysis  between two columns one is survived and onther is Embarked  ===========


# import numpy as np
# import pandas as pd
# import seaborn as sns
# import matplotlib.pyplot as plt
#
#
# pf=pd.read_csv('train.csv')
# print(pf.info())

# ais relationship ka matlab haa station C sy joo log jaray thiay ain ma sy 44% mar gy thiay aur 55% joo thiay voo bhaj gy thia
#   conculsion ma yeh bhi a saktah haa joo log station C sy jaray thiay anoo ny yeh to phr class 1 ko select kiyh haa yh phr
#   zayada  khavateen haa
# print(pd.crosstab(pf['Survived'],pf['Embarked'],normalize="columns")*100)



# ais rerationship ka matlab ha station  C Q aur S haa  ain station ma sy kitne kavahteen aur marad  jaray haa
# print(pd.crosstab(pf['Sex'],pf['Embarked'],normalize="columns")*100)


# ais ka matlab haa  class  1 ,2 ,3   ma sy kis station pr log joo haa voo kitne kitne bhatay haa
# print(pd.crosstab(pf['Pclass'],pf['Embarked'],normalize="columns")*100)



# ===================  bivariant analysis  between two columns one is survived and onther is age it is a relation
#   between numerial columns and  cotegorical columns   ===========



import numpy as np
# import pandas as pd
# import seaborn as sns
# import matplotlib.pyplot as plt
#
#
# pf=pd.read_csv('train.csv')
# print(pf.info())
# pf[pf['Survived']==1]['Age'].plot(kind='kde',label='Servived')
# pf[pf['Survived']==0]['Age'].plot(kind='kde',label='Not  Servived')
# plt.legend()
# plt.show()





# ===============   feature engineering  on the fare columns   ===========================

#
# import numpy as np
# import pandas as pd
# import seaborn as sns
# import matplotlib.pyplot as plt
#
#
# pf=pd.read_csv('train.csv')
# pff=pd.read_csv('test.csv')
#
#
# print(pf.info())
#
# # print(pf['SibSp'].value_counts())
# #
# # print(pf[pf['SibSp']==8])
# #
# # print(pf[pf['Ticket']=='CA. 2343'])
# #
# print(pff)
# print(pff.info())
#
# # print(pd.concat([pf,pff]))
# pf=pd.concat([pf,pff])
#
# print(pf[pf['Ticket']=='CA. 2343'])
#
# print("that show the individual columns ")
# pf['individual_Fare']=pf['Fare']/(pf['SibSp']+pf['Parch']+1)
# print(pf['individual_Fare'])
#
# # pf['individual_Fare'].plot(kind='box')
#
# print(pf[['individual_Fare','Fare']].describe())
#
#
# pf['family_size']=pf['SibSp']+pf['Parch']+1
# print(pf)
#
#
# def fransfrom_family_size(num):
#     if num==1:
#         return 'alone'
#     elif num>2 and num>5:
#         return 'small'
#     else:
#         return 'large'
#
# pf['family_type']=pf['family_size'].apply(fransfrom_family_size)
# print(pf['family_type'])
# print(pf)
#
# print(pd.crosstab(pf['Survived'],pf['family_type'],normalize="columns")*100)
#
#
# pf['surname']=pf['Name'].str.split(',').str.get(0)
#
# pf['title_name']=pf['Name'].str.split(',').str.get(1).str.strip().str.split(' ').str.get(0)
#
# # print(pf['title_name'].value_counts())
#
# pf['title_name']=pf['title_name'].str.replace('Rev.','other')
# pf['title_name']=pf['title_name'].str.replace('Dr.','other')
# pf['title_name']=pf['title_name'].str.replace('Col.','other')
# pf['title_name']=pf['title_name'].str.replace('Major.','other')
# pf['title_name']=pf['title_name'].str.replace('Capt.','other')
# pf['title_name']=pf['title_name'].str.replace('the','other')
# pf['title_name']=pf['title_name'].str.replace('Jonkheer.','other')
# pf['title_name']=pf['title_name'].str.replace('Dona.','other')
#
# print(pf['title_name'].value_counts())





# print(pf)



# ================= unnivaiant analysis on the cabin columns  ====================

import numpy as np
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt


pf=pd.read_csv('train.csv')
pff=pd.read_csv('test.csv')


print(pf.info())


print('that show the missing values  =',pf['Cabin'].isnull().sum()/len(pf['Cabin'])*100)

print(pf['Cabin'].value_counts().head(15))
# print(pf)
# print(pf['Cabin'].head(15))



# ========  fill the mssing values with M ============================



# print('find the missing values =', pf['Cabin'].isnull().sum())

pf['Cabin'].fillna('M',inplace=True)

print(pf)
print(pf['Cabin'].value_counts())


# ais ka matlab haa yeh joo haa cabin ki  ticket ho gyee ais ky phly character ko fetch kary gah  ==============

pf['deck'] = pf['Cabin'].str[0]
print(pf)
print(pf['deck'].value_counts())

print(pd.crosstab(pf['deck'],pf['Pclass']))


pd.crosstab(pf['deck'],pf['Survived'],normalize="index").plot(kind='bar')
# print(pd.crosstab(pf['Survived'], pf['deck'], normalize=True) * 100)

plt.show()







