# Introduction
This document details technologies and tools used to make project, as well as essential instructions, configurations and other information needed for development.
_____

## Table of Contents
- 1 [Technologies and tools](#1-technologies-and-tools)
    - 1.1 [Backend](#11-backend)
    - 1.2 [Frontend](#12-frontend)
    - 1.3 [Development tools](#13-development-tools)
- 2 [Setup](#2-setup)

_____
## 1 Technologies and tools ##
Following list contains tools and technologies currently in use or planned to be used, and is subject to change during project if needed.

### 1.1 Backend ###
+ **Django 1.8.9** -   a web framework for Python, hosting wide array of tools and extension for fast web development
    + **MySQL** -      database engine used in shared medicine database
+ **Github** -         an open repository for project documentation and code
+ **CircleCI** -       continuous integration service for automated application testing before deployment
+ **Heroku** -         web service that hosts web applications

### 1.2 Frontend ###
*No frontend technologies specified yet*

### 1.3 Development tools ###
+ **Python 3.5.1**
+ **Git**

----

## 2 Setup ##

### 2.1 Install for development ###
We assume you have development tools already installed

Clone repo to your local directory

    https://github.com/g-string/G-String_Project.git

Create virtualenv to same directory where all project files are

    virtualenv venv

Activate created virtualenv

```
source venv/bin/activate       # bash
venv/Scripts/activate.ps1      # windows powershell
```

Install packages

    pip install -r requirements.txt

And you should be good to go! Test it by running

    python manage.py runserver

