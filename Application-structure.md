In this page we will describe structure of directory and used software architecture pattern MVC.

## Directories structure

Web application in Vajko framework is divided into several directories. Whole structure of root directory is:
* **app** - contains all application logic.
* **vendor** - here is directory for third-party libraries loaded with composer of putted in manually
* **www** - only this directory is accessible from web. You put here all files required by client
* **.htaccess** - this is not a directory... we know, but this little file makes redirect in server side for all request to __www__ directory

Sandbox application contains in directory app contains:
* **controls** - here store all controllers
* **models** - here store all models
* **views** - here store all views
* **config.json** - this file contains page settings in JSON format.

_But there is one thing you go to know:_ [auto-loading](http://todo:booter) recursive loads PHP and JSON files located in **app** or **vendor** directory. This means that this directories can contains any structure. It is only on you how this structure will be. 

## Why MVC pattern?
Main reason for using architectural pattern is to keep code logically segmented and separated. Which naturally lead to creations of software architecture patterns. Those patterns describe how its parts/layers communicates between each other. This separation is reasonable and recommendated to use in any bigger project

Because all bigger project are using some of this patterns. There are more of them like MVP, MVA, MVVM,... most of which are just modification of MVC pattern. For more information see [wiki page](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller).

MVC pattern consists of this components:
* **Model** - object that contains and directly manipulating all **persistent stored data** and **data that contains state of application**. But caution, not state of other objects!
* **View** - presentation of data, which will be displayed to user. 
* **Controller** - objects that contains application logic or it part. Controller also select view used for data presentation. 

## Why all this separating?
Because you want to have your code nicely divided to logical parts in nice structured directories. **app** direcotry will separe all your app code from third-partys libraries, which are located in **vendor** directory (which is convection and its is needed by [Composer](https://getcomposer.org/))
All advanced and commonly used frameworks like [Symphony](http://www.getsymphony.com/), [Laravel](https://laravel.com/), [Nette](https://nette.org/en/) and others use similar directory structure. 

# Vajko framework MVC connections
Application of MVC in Vajko framework is follows:
* Model - not changed
* View - view is presented by separed PHP file. 
* Controll