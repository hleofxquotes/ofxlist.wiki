This tool can read a CSV file and generating OFX file for the following 4 types of transactions
1. Buy stock (BUYSTOCK)
1. Sell stock (SELLSTOCK)
1. Buy mutual fund (BUYMF)
1. Sell mutual fund (SELLMF)

Example of input CSV
```
txn_type,trade_date,symbol,units,unitprice,total,memo
BUYSTOCK,2022/08/25,TSLA,100.00,50.00,-5000.00,Buy Tesla stock
SELLSTOCK,2022/07/12,AAPL,-10.00,129.93,1299.30,Sell Apple stock
BUYMF,2022/06/11,VTI,35.00,191.19,-6691.65,Buy VTI mutual fund
SELLMF,2022/05/08,VOO,-12.00,351.34,4216.08,Sell VOO mutual fund
```

# Installation

To obtain the code, you can either 
* Download a zip file. From https://github.com/hleofxquotes/ofxlist, click on the green Code button, choose "Download zip" 
![image](https://user-images.githubusercontent.com/3376024/212760451-8116280a-e2d9-488a-8abd-954e93c8df31.png)
* Or use git clone the repository
```
$ git clone https://github.com/hleofxquotes/ofxlist.git
Cloning into 'ofxlist'...
remote: Enumerating objects: 47, done.
remote: Counting objects: 100% (47/47), done.
remote: Compressing objects: 100% (40/40), done.
remote: Total 47 (delta 13), reused 26 (delta 3), pack-reused 0
Receiving objects: 100% (47/47), 25.12 KiB | 12.56 MiB/s, done.
Resolving deltas: 100% (13/13), done.
```

# Prerequisites

* Require Python 3. You can download the "Stable Version" of Python 3 here: https://www.python.org/downloads/windows/
* and installation of some additional packages ([https://github.com/hleofxquotes/ofxlist/blob/main/requirements.txt](https://github.com/hleofxquotes/ofxlist/blob/main/requirements.txt)). I recommend create a virtual env to keep Python packages related to this project separated from your normal Python env. (see also: https://github.com/hleofxquotes/ofxlist/wiki/Why-virtual-env%3F)

```
$ cd ofxlist
# windows
py -m venv venv
# then activate
.\venv\Scripts\activate

# linux
$ python -m venv venv
$ source venv/bin/activate
```

### Install the required packages
```
pip install -r requirements.txt
```

### Sanity check

Test python version
```
(venv) PS C:\Users\hle\PycharmProjects\ofxlist> python --version
Python 3.11.1
```

Test that you have the required packages installed. You should see no error
```
(venv) PS C:\Users\hle\PycharmProjects\ofxlist> python -c 'import ofxtools'
```
If the required packages are not install, you will see something like this
```
(venv) PS C:\Users\hle\PycharmProjects\ofxlist> python -c "import ofxtools"
Traceback (most recent call last):
  File "<string>", line 1, in <module>
ModuleNotFoundError: No module named 'ofxtools'
```

# Genarate ofx file using sample input
```
(venv) PS C:\Users\hle\PycharmProjects\ofxlist> python src/invtranlist.py --input data/example1.csv --output example1.ofx --acctid 987654321        
# sys.argv=['src/invtranlist.py', '--input', 'data/example1.csv', '--output', 'example1.ofx', '--acctid', '987654321']
# Reading input from file=data/example1.csv
# Writing output to file=example1.ofx
```

You should be able to import example1.ofx into a test mny file and see that there are 4 transactions. 
You can also examine the generated example1.ofx using a text editor. No change will be made to your mny file until you import that generated OFX file.

## Pretty print
To pretty-print the OFX output, add argument '-p'. For example, note the '-p' argument at the end of the command-line
```
(venv) PS C:\Users\hle\PycharmProjects\ofxlist> python src/invtranlist.py --input data/example1.csv --output example1.ofx --acctid 987654321 -p     
# sys.argv=['src/invtranlist.py', '--input', 'data/example1.csv', '--output', 'example1.ofx', '--acctid', '987654321', '-p']
# Reading input from file=data/example1.csv
# Writing output to file=example1.ofx
```

## Argument can be set in invtranlist.ini
For example
```
[invtranlist]
# input CSV filename
input: ./data/my-input.csv

# to-be-generated OFX filename
output: my-output.ofx

date_string_format: %%d/%%m/%%Y

# trnuid:

# brokerid:

# account ID
acctid: 123456789

# pretty print the output
pretty_print:
```

Then you can just run
```
python src\invtranlist.py
OR
python src/invtranlist.py
```

Sample bat file
```
cd "C:\Users\xyz\Downloads\ofxlist-main" && call .\venv\Scripts\activate && python src/invtranlist.py
```


