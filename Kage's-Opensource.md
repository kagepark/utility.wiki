**j2s.py **: Convert json data to shell format or find data

Example)

Base JSON Data : {'A':{'B':{'C':1,'D':2},'E':3,'F':4}}

Find data of C :

$ python j2s.py A/B/C "{'A':{'B':{'C':1,'D':2},'E':3,'F':4}}"

1

Find data of E :

$ python j2s.py A/E "{'A':{'B':{'C':1,'D':2},'E':3,'F':4}}"

3

Get All data display:

$ python j2s.py None "{'A':{'B':{'C':1,'D':2},'E':3,'F':4}}"

A/B/C="1"

A/B/D="2"

A/E="3"

A/F="4"


**ksort.py **: Sorting row by column