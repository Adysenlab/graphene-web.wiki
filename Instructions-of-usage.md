## Create a new firebase app for your company

[Go to firebase](https://console.firebase.google.com/)

* activate the authentication **Google login** service  from console

## Download the source codes

* install git [from here](https://git-scm.com/downloads)

* optionally install gitDesktop GUI [from here ](https://desktop.github.com/)


* make a new folder 

* clone the gitproject [Go to Code ](https://github.com/Adysenlab/graphene-web)

## Configure the project 
* copy the credentials from the console and paste in code 

`var config = {`
  `apiKey: APP_SECRETS_HERE,`
  `authDomain: APP_SECRETS_HERE,`
  `databaseURL: APP_SECRETS_HERE,`
  `projectId: APP_SECRETS_HERE,`
  `storageBucket: APP_SECRETS_HERE,`
  `messagingSenderId: APP_SECRETS_HERE`
`};`
`firebase.initializeApp(config)`

* this code can be found here  [Go to file](https://github.com/Adysenlab/graphene-web/blob/master/src/js/app.js)

## Download tools required to use the code 


* Install nodejs [download here](https://nodejs.org/en/download/)


* download dependencies using npm ( _automatically available while using nodejs_ )

`npm install`


***

## Start deploying to firebase

* install firebase cli 

`npm i -g firebase-tools`

* login , select the created project and deploy to it

`firebase login`

`firebase init`

`firebase deploy`


* By now your website should be up and running . Optionally connect your own Domain to the firebase project hosting 


***


# Explore the new features in 

* read the docs [Read documentation](https://firebase.google.com/docs/)

* follow the [youtube channel](https://www.youtube.com/user/Firebase) 


***


 ## use our Communication channel to directly talk to our developers

 [Meet us on slack](https://join.slack.com/t/adysenlab/shared_invite/enQtNDIwMjkwNDU4NjQ3LTM0ZmQwYmNmNDBlNWJjZTVjOGU0Y2RhYTM2ZjBhNmYzZDEwMjFhMmY5ZDIzYWQ3NjEyYzNkZGI3YWViMzY1NjY)


***

for other products and services from partner organizations please  
* [adysenlab spinoffs](https://adysenlab.github.io/)

* [partners](https://adysenlab.github.io/)


***


### make a donation
our developers try hard to make their bread and butter . join  in , spread knowledge,  spread love.


