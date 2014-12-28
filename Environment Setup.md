Development Environment Setup
=============================

# Installing it locally

If you are going to code from Linux or Mac, do the following: 

## Installing Ruby and Rails

If you are spanish speaker, check whose links: 
 * [Guía de Instalación de Ruby] (http://uqbar-wiki.org/index.php?title=Gu%C3%ADa_de_Instalaci%C3%B3n_de_Ruby)
 * [Guía de Instalación de Rails](http://uqbar-wiki.org/index.php?title=Gu%C3%ADa_de_Instalaci%C3%B3n_de_Rails)

If you are English Speaker, check: 
  * [Gorails](https://gorails.com/setup)

In any case, well, you know, internet is full of information there :stuck_out_tongue_closed_eyes:.

We recommend using a version manager, particullary [rbenv](https://github.com/sstephenson/rbenv), but [rvm](https://rvm.io/) is ok too. 


## Installing PostgreSQL

```
sudo apt-get install postgresql
```

## Installing Haskell Platform 

_Only if you are going to develop the HSpec Server, or run integration tests_

## Debian/Ubuntu:

```
sudo apt-get install ghc cabal-install
cabal update
cabal install hspec
```

# Installing in cloud9

If you are too lazy to setup you own development environment from scratch, or if you use Windows, [cloud9](https://c9.io/) may be a good choice. 

## Installing Ruby on Rails

Ruby commes bundled with cloud9, and since you have different VMs for each workspace, no Version Manager is needed. Just do the following: 

```
bundle install
```

## Installing Postgre

```
sudo apt-get install postgresql
sudo service postgresql start
sudo su postgres
psql
```

Now execute the following steps: http://stackoverflow.com/questions/16736891/pgerror-error-new-encoding-utf8-is-incompatible

And also create the db: 

```  
create role mumuki with createdb login password 'mumuki';
ctrl D
exit
```

Then execute the following steps: http://stackoverflow.com/questions/26545746/cloud9-postgres
