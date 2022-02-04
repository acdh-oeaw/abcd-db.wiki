Welcome to the abcd-db wiki!


get the data

* in the list view of e.g. Event class select those properties/columns you'd like to donwload, e.g. https://abcd.acdh-dev.oeaw.ac.at/archiv/event/?columns=main_text&columns=notes_lit&columns=notes_img&columns=notes_facs&columns=notes_archive&columns=notes_text&Filter=Search

* click on the Download drop down button and select "CSV" (you are downloading about 10MB, so there might be some chances you run into some timeout issues, but I tried to download the data selected above as CSV which worked)

save the data and use it to process/play/tryout

e.g. with pandas df

```python
import pandas as pd

file_name = './path/to/the/download.csv`
df = pd.read_csv(file_name)

for i, row in df.iterrows():
    do something 
```