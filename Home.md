Welcome to the abcd-db wiki!


get the data

* from the gsheets [Bruckner_DB_20220204](https://docs.google.com/spreadsheets/d/1oG_DsN_MkAXg8mR-WmPANMyuZYbWllsNLQ6blGE_70E) and [Literatur_DB_20220204](https://docs.google.com/spreadsheets/d/17lfhVUW6RYSdwkSoginK0uKMI_Dn-iGPgAw1wcKgnHI)

save the data and use it to process/play/tryout

e.g. with pandas df

```python
import pandas as pd

file_name = './path/to/the/download.csv`
df = pd.read_csv(file_name)

for i, row in df.iterrows():
    do something 
```