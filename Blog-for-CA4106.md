Welcome to the Cloud9-Team22 Blog!

**Week 13 - Fri 24 Apr 2020**

Alan:

I changed the settings in the GCP IAM Admin for the project so that Wandri now has the role of 'Owner', it turns out that an 'Editor' can't give access to remote IP addresses (which Carles & Bashayar are using for getting the front-end to talk to the back-end). Everything with the backend was finished last week so this week was just tidying up loose ends and getting everything finished off ready for submission. We had our final team meeting on Thursday and we all signed-off on the Presentation Slides and the Video which have both now been submitted.

Overall the project was successful and we worked well as a team and finished with time to spare. As with every project it could be worked on and improved no end, but I think we struck a good balance and have learned a lot. I'm particularly happy with the familiarity I now have with Google Cloud Platform and now I know it's a platform I can use in future projects. I'm also curious to find out for myself how GCP compares to AWS and MS Azure in practice; but I'm definitely happy with our decision to use GCP for this project. I enjoyed the project and it was good working in a team with people bringing different skillsets and everybody learning along the way.

Carles:

Since I have been unsuccessful in deploying the app in the Google App Engine, experiencing errors when deploying, and after trying different YAML files and not finding references for solving the issues I was having, I decided to start trying different ways of deploying our app and preserve all its functionalities.

First I tried to manually upload all the content to Google App Engine, but I had the same issues plus I was unable to control many parameters of the machine such as firewall rules.

Then, even if at the begging I thought it might be "killing flies with cannons", I decided to create my own virtual machine in Google Compute Engine, creating my own interface and asking for a public IP. Then I created a couple of firewall rules to avoid any issue during the interaction from both the user and the MySQL server. After doing that I prepared the machine to have all the packages the app need and finally, I deployed and test the app there. Unfortunately, I encountered the problem that reaching the ports I was able to broadcast from this machine was not working from the internet. To solve that I used Ngrok to broadcast the app through the localhost, successfully making our app see the light.

I might not be the most elegant solution but it is working, it can scale the capacity and also the technologies dwelling within the app since the server is easy to manage, and it is also secure.

Since I was new in what building a frontend and interacting with databases regards, I am really happy I had the chance to learn that many technologies: 3 Google Cloud services (App Engine, Compute Engine and Cloud SQL), HTML and CSS, YAML file structure, Flask and SQLalchemy and Ngrok.


Bashayar:

I created all the files that are required to do the deployment step. First, I tried to deploy the app to the google cloud engine, however, I experienced errors with this method as the MySQL refused to connect. To solve the issue, I tried another version of YAML file, however that failed to deploy as well. 

I then used an alternative approach using Compute Engine, I created my own virtual machine and deployed the app. however, the same errors occurred and the deployment was not successful. I tried all the Google suggested to resolve these errors but unfortunately I was not able to deploy the app.

I recorded my video describing the frontend while run it locally and upload it to the Google Drive. 


**Week 12 - Fri 17 Apr 2020**

Alan:

I created the **Cloud SQL** instance and ran the MySQL script to create the database and insert the data. I did some CRUD tests using **Google Cloud Shell** and the DB is working well. I have enabled **Cloud SQL Admin API** which will allow connections from **Google App Engine** so the GUI can access the MySQL database on the Cloud SQL instance. I also created a new USER on the database to allow the GUI to access the DB, this is for security as we don't want the GUI to have root access to the database.

Getting the script to Google Cloud Shell was not as straightforward as one would wish. Initially I pushed the file to github, and I downloaded to Cloud Shell using curl, but it was HTML'ised. Then I zipped the script and put that on github, pulled it into Cloud Shell using curl, alas same problem. So being expeditious I used the nano editor in Cloud Shell and pasted in the script; simple and effective. Ideally one could use MySQL Workbench but there's quite a bit of rigmarole in setting that up and for a simple once-off push of the script it made more sense to just the DB up and running now.

I created a file CA4106_ConnectionCredentials in the Project shared folder in Google Drive with the details required to connect Google App Engine with the Google Cloud SQL instance.

I recorded my video describing the backend and database - Google Cloud Platform, Cloud SQL, Cloud Shell, MySQL Workbench and Github. It was fairly straightforward using a Mac (Shift-Cmd-5) is the shortcut you need. There is a slight lag between starting the video and it actually recording so give it a few seconds before beginning (even with the delay set to 0). I uploaded the video to the shared drive for the project, next stop Hollywood! I updated the slides to reflect the research, tools & technologies learned, application development, deployment to cloud, problems encountered and solutions, teamwork  etc. Our github repo is public so there is no need to explicitly add Ray to be able to view it.

Wandri:

I went through theBasic MySQL Tutorial (https://www.mysqltutorial.org/basic-mysql-tutorial.aspx) to freshen up on my SQL knowledge. I used the Cloud Shell and credentials Alan provided us with to connect to the Database he setup for us on the Google Cloud Platform and tested some of the basic commands from the tutorial that would not change the format of the tables.

I typed out a couple of example queries we can execute in the file QueryScript_Wandri.sql and added it to our GitHub repository. The code located here: https://github.com/GoogleCloudPlatform/python-docs-samples/blob/master/cloud-sql/mysql/sqlalchemy/main.py shows how the queries can be executed in the app engine.

Wandri + Carles:

We connected the frontend and backend on a local host and tested to see if a client can connect to the database server. The app now just has to be deployed with the Google App Engine and some more frontend functionality is being worked on by Carles. 

Carles:

I coded the webpage that will act as a frontend of the app. The app is able to show users, to create new users and delete users. I started from the example I did to learn the technologies and added the necessary files and commands to make it work as we want. For being able to talk with the Cloud SQL server I had to use the credentials that Alan and Nuki provided to me to create a socket that serves as a proxy. With that, I was able to finish the queries to the database from the frontend in local.

Main tools I have used to create that have been Flask and SQLalchemy.

With that done and successfully running in my laptop, I started to prepare the content to be able to deploy the app in the Google App Engine, so I gathered all the libraries in the app folder and coded the YAML file. 

Bashayar:

I coded another webpage to represent the frontend of our project's application. This frontend has two main features. The first feature is an employee tracker in which records of existing employees can be accessed by searching either the employee username or ID number. This will then display the employee's details and allow you to edit or delete those records. The second feature for the front page allows the user to add new employees to the database. 

From previous beginner training on a simple example, I applied my knowledge further to build the frontend using  two tools; Flask and PyMySQL. Using a credential key given to me by the backend group and a proxy, the webpage managed to pull the data from the Cloud SQL server. This allowed me to test my queries to figure out if there are any errors in my code. Once all error were resolved, the frontend ran locally.

This task was quite challenging, as it was my first time creating a webpage using such tools. However, it was an opportunity to develop a new skill which will be of benefit in my work to come.

The next step would be to deploy my frontend to the Google cloud engine.            

  

**Week 11 - Fri 10 Apr 2020**

Alan:

I looked at the different Google Cloud SQL tutorials available on [Google Cloud SQL](https://cloud.google.com/sql), and did the codelab [Create a Managed MySQL database with Cloud SQL](https://codelabs.developers.google.com/codelabs/cloud-create-cloud-sql-db/) which was very good. The worst part of it is you have to create a Billing Account and give Google your card details, although they give you $300 (€278) credit to use within 12 months. It's important to remember to delete the billable resources when you're finished with them otherwise you will continue to be billed for them. They do say they won't charge you unless you explicitly choose to go on the paid option, hopefully the project is done before the free credit runs out.

The codelab was the first time I've used Google Cloud Shell - it gives you a bash command line in your browser - very useful indeed :) It will allow for downloading resources (.sql files, .dump files, etc.) to use with the Cloud SQL database for this project.

I researched which IDE might be useful for developing the database, requirements are that it works with MySQL, integrates well with Google Cloud Platform and/or github. I looked at MySQL Workbench, Toad, SQuirreL SQL, and [MySQL Workbench](https://www.mysql.com/products/workbench/) is my first choice; since it ticks all the above boxes. I also found a guide [Connecting MySQL Workbench to Cloud SQL](https://cloud.google.com/sql/docs/mysql/admin-tools#workbench) which walks through connecting a local install of MySQL Workbench to Google Cloud SQL. This reinforces the earlier observation that GCP is well supported.

We had a team meeting on Zoom after class. I will create a new project on GCP which Wandri and I will use, while Carles will maintain a separate project for the front end. We will work on our respective parts of the project and meet again next week to handle getting the front and back ends communicating. We also listed the various use-cases for the front-end (CRUD).

I created the project on GCP and added Wandri as an Editor. I searched the internet and found a sql script that I can use to create a sample database and insert some data. The script was written in MSSQL so I had to make changes to comply with MySQL syntax - I list the differences in the comments in the script. I downloaded and installed MySQL Workbench generated an EER from my modified script. I created a local git repo and added the script, the EER Diagram, and some housekeeping files README etc. and then pushed these to the github repo so they are available to the team.
![EER Diagram](https://github.com/Cloud9-2020/Cloud9-Team22/blob/master/EER-Diagram.png)
The EER diagram makes it easy to understand the structure of the database, the diagram and the script are on the [project github page](https://github.com/Cloud9-2020/Cloud9-Team22)

Carles: 

I did the [Deploy Spring Boot Application in App Engine standard](https://codelabs.developers.google.com/codelabs/cloud-app-engine-springboot/index.html?index=..%2F..index#0) Codelab tutorial to use what I learnt with the other tutorial and set a first version of the front end in the Google App Engine.

Since I was unhappy with Spring because I had many problems when deploying it to Google App Engine, I switch to Flask and followed this [introduction](https://www.freecodecamp.org/news/how-to-build-a-web-app-using-pythons-flask-and-google-app-engine-52b1bb82b221/) to it. In this walkthrough, I managed to create a simple app where the user can check the weather for a set of given locations.

To make it work I had to learn a little bit about CSS and HTML but in the end I think that using Flask is better than Spring given that the deployment is easier with it.

Bashayar:

I agree with carles. Flask was much more user friendly to work with. I followed the same tutorial (https://www.freecodecamp.org/news/how-to-build-a-web-app-using-pythons-flask-and-google-app-engine-52b1bb82b221/) to create a weather app for specific location. I had to learn few things about a HTML and CSS especially with the code format.


**Week 10 - Fri 03 Apr 2020**

Alan:

Additional information about the Assessment requirements were emailed to all groups today. I created a project folder on Google Drive which will allow us to share and collaborate on documents etc. together. I created an outline of our Google Slides outline presentation which is one of the deliverables for this assessment.

I considered a traditional LAMP approach which could be hosted locally - but that's not cloud based - even though I could make it available on the internet it isn't scalable etc. Next option considered was a hosted LAMP with a company who provide web hosting e.g. [Blacknight.ie cloud hosting](https://www.blacknight.com/cloud-hosting/). However, that requires a good bit more setup work, not to mention the cost of €12.95 per month. So I decided to look at the options provided by Google, specifically [Google Cloud SQL](https://cloud.google.com/sql) which provides "*Fully managed relational database service for MySQL, PostgreSQL, and SQL Server*" which can be connected to from "*your workstation, as well as App Engine, Compute Engine, Kubernetes, and BigQuery*". But which of these options is best to connect to Cloud SQL? Well it seems [Google App Engine](https://cloud.google.com/appengine) is the best choice since it allows you to "*Build highly scalable applications on a fully managed serverless platform*" with languages like Python, Java, PHP, Node.js, C# etc. Both these are well documented and supported there's even a guide on [Connecting to Cloud SQL from App Engine](https://cloud.google.com/sql/docs/mysql/connect-app-engine) ;)
It'd also be worth looking at other Cloud Computing providers like Amazon Web Services, and Microsoft Azure. But for now it looks like a MySQL database hosted on Google Cloud SQL with a Python application running on Google App Engine is the way to go.

I watched a YoutTube video [AWS vs Azure vs GCP | Amazon Web Services vs Microsoft Azure vs Google Cloud Platform](https://www.youtube.com/watch?v=n24OBVGHufQ) and it was informative, Google Cloud is still the front-runner due to having a free tier, convenience (work with DCU gmail etc.), integration, in addition to all the Cloud services they all provide. One error in the video is that Google Cloud SQL does now support SQL Server (in addition to MySQL and PostgreSQL). Another video I watched [An Introduction to GCP for Students](https://www.youtube.com/watch?v=JtUIQz_EkUw) was quite informative too but you can skip the first 23 minutes!

We had a team meeting on Zoom and Alan and Wandri will work on the backend, Carles and Bashayar will work on the front-end. We are using pair-programming so that the project is robust against members being unavailable- particularly important in the current global pandemic of COVID-19. We plan to have a Minimum Viable Product by next Thursday, or at least a prototype running. We will meet again next Tuesday to discuss progress, and in the meantime we will each progress our task by researching and doing tutorials etc.

Wandri:

I worked through the tutorial: Spring Pet Clinic using Cloud SQL (https://codelabs.developers.google.com/codelabs/cloud-spring-petclinic-cloudsql)
The tutorial makes use of the Spring PetClinic source code on Github, which is a sample Spring-based application and the Spring Boot Starter for Google Cloud SQL which makes code projects easier to manage (https://spring.io/projects/spring-cloud-gcp).

I also had a look at using Oracle for the project since I have worked with Oracle before. But since no one else has used it, it seems like Google's Cloud Platform is better to use since there are a lot more tutorials and information available for new users.

Carles:

I have been learning on how to create the Frontend using Spring following this tutorial: (https://spring.io/quickstart) and I have also gone through a couple of examples that also used Spring that could be useful when coding the final version.

To be able to deploy the code, I have been learning on how to use google app engine. I have checked an old example that gives a easy example of a Spring code here: (https://medium.com/google-cloud/getting-started-with-google-app-engine-and-spring-boot-in-5-steps-2d0f8165c89), but there are some changes that this requieres to work.

Bashayar:

Me and Carelss are responsible for the frontend in the project. I was looking at the available options for creating the frontend. The suggested tools were Spring or python's Flask framework. I faced few problems with Deploy Spring Boot Application tutorial. So, I started with Hello world using python language to understand the app engine essential since Python is the only language that I'm familiar with it. The application was simple python that use Flask web framework. I completed the tutorial and managed deploying it to App Engine. https://console.cloud.google.com/appengine/start?project=bash-talks&organizationId=999744533918&src=ac&walkthrough_tutorial_id=python_gae_quickstart.
https://8080-dot-11466672-dot-devshell.appspot.com/?authuser=0. I watched videos and search to understand flask and the terms that associated with it. 


**Week 9 - Fri 27 Mar 2020**

Alan:

I looked into the Cloud Computing tutorial which was linked into the Google Sheet. It was confusing about which tutorial to do because the original linked tutorial was [Build a Node.js Web App using Google Cloud Platform](https://codelabs.developers.google.com/codelabs/cloud-nodejs/#0), but (by looking at the Google Sheet Change Log) last week the tutorial was changed to [Connecting to Cloud SQL from App Engine”](https://cloud.google.com/sql/docs/mysql/connect-app-engine).
In any event, it looks at this stage like Cloud SQL and App Engine is the way to go, most likely with MySQL (rather than PostgresSQL OR SQL Server). The Rubric is due to be uploaded today so hopefully that will narrow the specification somewhat so we know the functionality our App should have. We chatted on WhatsApp Thursday and decided to meet again once the Rubric is available, as then we will have a better idea of what is expected for the project and can come up with firm ideas about the project, roles, schedule etc.

Wandri:

I completed the recommended Codelab tutorial: Build a Node.js Web App using Google Cloud Platform (https://codelabs.developers.google.com/codelabs/cloud-nodejs/index.html?index=..%2F..index#0)

Carles:

I have also completed the Codelab tutorial provided in the spreadsheet.
I have also downloaded Adobe Premiere and viewed a couple of examples that could help when preparing the video.

Bashayar:

I went through the tutorial that provided the in the spreedsheet and I watched videos in Youtube how to use the Codelab and app engine.   


**Week 8 - Fri 20 Mar 2020**

Alan:

We had a group chat on WhatsApp to discuss the project and plan our next steps. We agreed to hold another meeting next week where we will discuss the actual application we want to create.
I looked at the best way to host the blog on github because that idea was new to me. I first checked out setting up a Github Page but that didn't seem an appropriate option. I setup an organization on Github (Cloud9-2020) and started a project (Cloud9-Team22). So it looks like using the Wiki tab is a good option for our project diary - so I decided to try it and here we are, Hello Diary! :) I emailed the group for their github usernames so I can add them to Cloud9-2020.


