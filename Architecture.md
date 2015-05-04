Architecture
============

# Overiew

Mumuki consist of a [main server](https://github.com/uqbar-project/mumuki), written on Ruby on Rails, which stores exercises, submissions and users. It is deployed on Heroku with [Unicorn](http://unicorn.bogomips.org/).

Then we have test runners servers:
   * [HSpec (Haskell) server](https://github.com/uqbar-project/mumuki-hspec-server)
   * [PLUnit (Prolog) server] (https://github.com/flbulgarelli/mumuki-plunit-server)
   * [Rspec (Ruby) server] (https://github.com/aguspina/mumuki-rspec-server)

Those servers are aimed to be generic, so that they could be used outside the scope of Mumuki.   

We want to make those servers easily pluggable, providing each one test running capabilities, and metadata consumed by the ruby app. 

In order to keep things simple, concerns like load balancing for test servers is resposibility of each server. We could move that logic to the mumuki core in the future. 

Test Runners are called synchronously from the platform - we know this should be modified but it just works by now.  
