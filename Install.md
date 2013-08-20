## 1. Requirements

*wtop* requires [Python 2.6](http://www.python.org) or higher to run.

*logrep* will use the [MaxMind GeoIP library](http://www.maxmind.com/app/geoip_country) if it is installed. This enables the `cc` (country code) and `country` fields. They are pretty nifty so we recommend it.


## 2. Getting wtop

Get the latest version from the GitHub [releases](https://github.com/ClockworkNet/wtop/releases).


## 3. Installing

This will install the `wtop` and `logrep` programs to your executable path. See [CookbookLogrep the Cookbook] for lots of examples and useful queries, and [UsingLogrep] for a full explanation of the command-line options.


### BSD, Mac OS X, Linux and Unix

#### From PyPI via [pip](http://www.pip-installer.org/en/latest/installing.html)
```plain
$ sudo pip install wtop
```

#### From Source
```plain
$ tar zxvf wtop-0.7.tar.gz
$ cd ./wtop-0.7
$ sudo python setup.py install
```

#### Debian/Ubuntu as a package
```plain
$ sudo aptitude install build-essential
$ tar zxvf wtop-0.7.tar.gz
$ cd ./wtop-0.7
$ dpkg-buildpackage -b -nc -uc -us
$ dpkg -i ../wtop_0.7_all.deb
```

### Windows
Unzip the archive
```plain
   C:\wtop-0.7> python.exe setup.py install
```

### 4. Configuring Apache

*Please Note:* By default Apache `LogFormat`s do *not* have the `%D` (microsecond response time) directive. *You must have at least `%s`, `%r`, `%t` and `%D` in your `LogFormat` in order to use wtop*. You can use logrep without `%D`, but you will not be able to use the `msec` field.


*Example: before*
```apacheconf
LogFormat "%h %l %u %t \\"%r\\" %>s %b" common
CustomLog logs/access_log common
```

*Example: after*
```apacheconf
LogFormat "%h %l %u %t \\"%r\\" %>s %b %D" common
CustomLog logs/access_log common
```


## 5. wtop.cfg

The configuration file is installed as `/etc/wtop.cfg` (Unix) or `<PYTHON_HOME>\wtop.cfg` (Windows). Take a look at it to configure the location of your log files, any URL classes you want, and so forth.

See [wtop.cfg](https://github.com/ClockworkNet/wtop/blob/master/wtop.cfg)