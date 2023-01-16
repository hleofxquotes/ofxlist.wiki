This tool can read a CSV file and generating OFX file for the following 4 types of transactions
1. Buy stock (BUYSTOCK)
1. Sell stock (SELLSTOCK)
1. Buy mutual fund (BUYMF)
1. Sell mutual fund (SELLMF)

Example of input CSV
```
txn_type,trade_date,symbol,units,unitprice,total
BUYSTOCK,2022/08/25,TSLA,100.00,50.00,-5000.00
SELLSTOCK,2022/07/12,AAPL,-10.00,129.93,1299.30
BUYMF,2022/06/11,VTI,35.00,191.19,-6691.65
SELLMF,2022/05/08,VOO,-12.00,351.34,4216.08
```

# Prerequisites

* Require Python 3
* and installation of some additional packages ([https://github.com/hleofxquotes/ofxlist/blob/main/requirements.txt](https://github.com/hleofxquotes/ofxlist/blob/main/requirements.txt))

# Installation

To obtain the code, you can either 
* Download a zip file
* Or use git clone the repository
