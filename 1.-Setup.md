# Django

## Build Python 3.6.9 from sources

Installation process is detailed [here](https://github.com/instabot-py/instabot.py/wiki/Installing-Python-3.7-on-Raspberry-Pi)

1. Install the build tools :
```
sudo apt-get update -y
 sudo apt-get install build-essential tk-dev libncurses5-dev libncursesw5-dev libreadline6-dev libdb5.3-dev libgdbm-dev libsqlite3-dev libssl-dev libbz2-dev libexpat1-dev liblzma-dev zlib1g-dev libffi-dev -y
```
2. Fetch last version of Python (Python 3.7.4 as of writing, but Django 2.2 doesn't like it for now)
```
wget https://www.python.org/ftp/python/3.6.9/Python-3.6.9.tar.xz
 tar xf Python-3.6.9.tar.xz
 cd Python-3.6.9
 ./configure
 make
 sudo make altinstall
```

## Django

1. Install Django:
```
pip3.6 install Django
```

2. Create the project:
```
django-admin startproject Boilr_project_<version>
```

3. Create an app:
```
python3.6 manage.py startapp Boilr
```
4. Follow [this tutorial](https://docs.djangoproject.com/en/2.2/intro/tutorial01/) and the next ones

5. Run server so it can be accessed from an other device:
```
python3.6 manage.py runserver 0:8080
```
6. Access the views from any web browser on http://raspberrypi:8080/boilr

