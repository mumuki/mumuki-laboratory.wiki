# Installing Ruby and Rails

## Installing it locally

If you are going to code from Linux or Mac, do the following: 

If you are spanish speaker, check whose links: 
 * [Guía de Instalación de Ruby] (http://uqbar-wiki.org/index.php?title=Gu%C3%ADa_de_Instalaci%C3%B3n_de_Ruby)
 * [Guía de Instalación de Rails](http://uqbar-wiki.org/index.php?title=Gu%C3%ADa_de_Instalaci%C3%B3n_de_Rails)

If you are English Speaker, check: 
  * [Gorails](https://gorails.com/setup)

In any case, well, you know, internet is full of information there :stuck_out_tongue_closed_eyes:.

We recommend using a version manager, particullary [rbenv](https://github.com/sstephenson/rbenv), but [rvm](https://rvm.io/) is ok too. 


## Installing in cloud9

If you are too lazy to setup you own development environment from scratch, or if you use Windows, [cloud9](https://c9.io/) may be a good choice. 

Ruby commes bundled with cloud9, and since you have different VMs for each workspace, no Version Manager is needed. Just do the following: 

```
bundle install
```

#### Troubleshooting
If you have an error similar to:

```
Your Ruby version is 2.1.5, but your Gemfile specified 2.0.0
```

You should install ruby 2.0.0 and set it as default:

```
rvm install ruby-2.0.0-p598
rvm --default use 2.0.0
```

# Installing PostgreSQL

## Locally 
```
sudo apt-get install postgresql
sudo service postgresql start
sudo su postgres
psql
create role mumuki with createdb login password 'mumuki';
CTRL + D
```

## On Cloud9

It is the same, but, before right creating the mumuki role, execute the following steps: 
  * http://stackoverflow.com/questions/26545746/cloud9-postgres
  * http://stackoverflow.com/questions/16736891/pgerror-error-new-encoding-utf8-is-incompatible

# Installing Haskell Platform 

_Only if you are going to develop the HSpec Server, or run integration tests_

```
sudo apt-get install ghc cabal-install
cabal update
cabal install hspec
```