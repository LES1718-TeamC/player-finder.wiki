## Jenkins
* Jenkins is an open source automation server written in Java. Jenkins helps to automate the non-human part of software development process, with continuous integration and facilitating technical aspects of continuous delivery. 


![Pipeline](https://github.com/LES1718-TeamC/player-finder/blob/staging/docs/CICD/Screenshot%202017-12-09%2018.43.58.png?raw=true)

* JaCoCo is a free code coverage library for Java, which has been created by the EclEmma team based on the lessons learned from using and integration existing libraries for many years.

![Jacoco/Build](https://github.com/LES1718-TeamC/player-finder/blob/staging/docs/CICD/Screenshot%202017-12-11%2021.36.01.png?raw=true)
http://10.227.243.22:8080/job/player-finder-dev-new/

## Heroku
Heroku is a cloud platform as a service (PaaS) supporting several programming languages that is used as a web application deployment model. 

![Heroku](https://github.com/LES1718-TeamC/player-finder/blob/staging/docs/CICD/Screenshot%202017-12-11%2020.26.18.png?raw=true)

https://player-finder-prod.herokuapp.com

### Deploying to Heroku

Before running the sub-generator, you must install the Heroku toolbelt, and have a Heroku account created.

You must also create a Heroku account and log in with the toolbelt by running the following command:

**$ heroku login**

Enter your Heroku credentials.

Email: YOUR_EMAIL

Password (typing will be hidden): YOUR_PASSWORD

Authentication successful.

To deploy your application to Heroku, run this command:

**jhipster heroku**

This should package your application in “production” mode, create an Heroku application with a database, upload your code, and start the application.