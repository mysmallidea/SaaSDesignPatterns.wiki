## Essentials

* [Traction Stack](http://tractionstack.com)
* [Case Study: 13 Pre-Launch Traffic Strategies for Startups (Part 1 of 3)](http://www.softwarebyrob.com/2012/10/16/case-study-13-pre-launch-traffic-strategies-for-startups-part-1-of-3/)

## Easy, affordable Marketing Tools

* Drip
* SumoMe

## Pre-launch landing pages

Landing page services: 
* Instapage
* LaunchRock
* Unbounce
* https://www.prefinery.com
* https://kickofflabs.com

Advantages: 
* A/B split testing 
* Easy hosting
* Easy setup
* Easy design, lots of templates. 

Disadvantages of hosted landing page services: 
* Expensive (may cost more than it costs to host your app's beta)

## Self-hosted landing pages:

### Build-in to your app. 
Build the marketing pages into your app and launch the app on Heroku or DigitalOcean. 

Advantages: 
* No additional hosting - hosted with your app.
* Complete control. 
* Integration with your signup form. 
* Integration with your css & design

Disadvantages: 
* No easy a/b split testing (can use rubygems)
* You're on the hook for design. 

### Self-host with Sinatra or plain-old HTML
One nice thing about Sinatra is that you can build some basic logic into your landing page and possibly even build a very basic MVP with some logic, without the weight and dependencies of a full-scale Rails app. 

Sinatra apps are a breeze to deploy to Heroku: 

    $ git init
    $ heroku create MyFreakingAwesomeApp
    $ git add .
    $ git commit -m "Initial static site template app"
    $ git push heroku master
    # Bam, you're done
    $ heroku open
    # opens in browser

DIY resources: 
* https://github.com/hashrocket/coming-soon
* https://github.com/renderedtext/coming-soon