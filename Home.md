Welcome to the polygon wiki!

**What I need to install before checking out the code?**
- git
- maven

**How to configure git after installation ?**
 - Setup your git-hub username and email after installation
 - git config --global user.name "Manmay"
 - git config --global user.email manmay.e.mohanty@gmail.com

**How to check out the code to my local machine ?**
- open git bash
- move to the directory of your choice ex: "cd workspace"
- execute the command "git clone https://github.com/Manmay/polygon.git"

**How to build the project on my local machine ?**
- open git bash
- move to the directory where you checked out the code  ex : "cd workspace/polygon"
- execute the maven command to build "mvn clean install"

**How to start the application locally ?**
- open git bash
- build the project as mentioned above
- execute the maven command "mvn spring-boot:run"

**How to ensure application started successfully ?**
- Open a browser on you machine
- Put "http://localhost:8080" on the address bar
- If it will prompt you to login then application started successfully
- Otherwise you can check the console if any error occured

**How to stop the application running locally ?**
- Press Ctrl+C in the command prompt where it is running

**How to discover and test the REST APIs exposed by the application ?**
 - Swagger is configured with the application to make documentation and testing of APIs easier.
  Application provides a nice UI to discover and test the APIs exposed by it.
  We call it "sandbox".  To discover and test the APIs exposed by the application start the application 
  and access the sandbox page with the URL 
  [http://localhost:8080/api/index.html](http://localhost:8080/api/index.html)


**How to run polygon with a specific profile ?**
- with maven : mvn spring-boot:run   -Dspring.profiles.active={profile}
- with java  : java -jar polygon.*.jar --spring.profiles.active={profile}

Current Profiles : test,dev

If we have error in running the application by OutOfMemory: java heap space


command:  screen java -Xmx700m -jar polygon-0.0.1-SNAPSHOT.jar --spring.profiles.active=test &

It will increase the space to 700MB which help the application to start up.

