Start Cobra Web Server Service
```
$ python cobra.py --help
usage: cobra.py [-?] {shell,scan,db,runserver,start,statistic} ...

positional arguments:
  {shell,scan,db,runserver,start,statistic}
    shell               Runs a Python shell inside Flask application context.
    scan
    db                  Perform database migrations
    runserver           Runs the Flask development server i.e. app.run()
    start               Runs the Flask development server i.e. app.run()
    statistic

optional arguments:
  -?, --help            show this help message and exit
```

Start Cobra
```
$ python cobra.py start
```