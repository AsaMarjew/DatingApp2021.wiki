After finally completing the project, I want to show my work to everyone. But my application is now only local (and as code on github). I want to be able to show my application to people online. This can be done through deployment. There are several ways to do this. But first some information about why we deploy websites.

# Background information
Developers deploy their applications to test some features with customers. This is all part of deployment strategies. From a business point of view, you deploy to:
* How to minimize application downtime, if any.
* How to manage and resolve incidents with minimal impact on users.
* How to address failed deployments in a reliable, effective way.
* How to minimize people and process errors to achieve predictable, repeatable deployments. (Application Deployment and Testing Strategies, z.d.)

But in this case, we just want to see if the application works on a target device, whether it be a test server, production environment, or a user's computer or mobile device. (Sumo Logic, Inc., 2021)

# Heroku
For deployment, I used Heroku, which is a cloud platform as a service (PaaS) that supports Node.js. This means that you can host your app on the Heroku server so that you do not need your own dedicated server.

What makes Heroku useful is that you can connect it to your Github repo so that it updates automatically. You set it up once and then you have a live website that stays up to date when you're done working. (About Heroku | Heroku, 2021)