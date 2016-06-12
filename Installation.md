## Clone Code
```
git clone https://github.com/wufeifei/cobra.git
cd cobra/
```

## Install Dependencies

Python Modules
```
sudo pip install -r requirements.txt
```
Install Cloc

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