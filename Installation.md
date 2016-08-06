## Clone Code
```
git clone https://github.com/wufeifei/cobra.git
cd cobra/
```

## Install System Dependents
```
# Python
[sudo] yum install Python-devel

# MySQL
[sudo] yum install MySQL-python
[sudo] yum install mysql-devel

# PIP
[sudo] yum install epel-release
[sudo] yum install python-pip

# gcc-c++
[sudo] yum install gcc-c++
```

## On Mac OS X
```
# grep
brew install ggrep

# find
brew install findutils
```

## Install Python Dependents
```
cd /path/to/cobra
[sudo] pip install -r requirements.txt
```

## Config Database(mysql) And Source db.sql
```
mysql -uroot -p
mysql> source /path/your/cobra/db.sql
```

## Config Cobra
```
cp config.example config
vim config
```

## Start Cobra
```
python cobra.py start
```