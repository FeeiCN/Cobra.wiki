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

## Config Cobra
```
cp config.example config
vim config
```

## Initialize Database Structure & data
```
python cobra.py install
```

## Start Cobra
```
python cobra.py start
```

## Next Step
- [Usage Cobra](https://github.com/wufeifei/cobra/wiki/Usage)