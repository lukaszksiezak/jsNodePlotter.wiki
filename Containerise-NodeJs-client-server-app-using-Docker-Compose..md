# Client-Server Node.JS application containerized in Docker.  

An article I present, is a practical walk-through Docker, Docker-Compose, NodeJS and MongoDb containerization and socket communication between containers (socket.io). The application itself is a Node hosed, AngularJS application, presenting real time signals on the webpage. For testing purposes, data provider was implemented, in order to feed the charts with some 'random' data. 

As I wanted to focus on practical part, I skip theoretical intro explaining Docker basics. If you think, that you may need some introduction to Docker concept, I encourage you to go through Docker documentation and articles already available in the web. At the end of the article I listed a few links, in my opinion, worth reading.  

## Content

1. Intro: Docker - should I use it? Well, it depends...
2. Example app: presentation of the application: architecture, files organization, screenshots.
3. Containerizing application: Docker and Docker-Compose: setup, build and deploy.
4. Outro
5. Docker FAQ with links.


## Intro

`It works on my machine`. Everyone in the industry heard that sentence and, most of the times, it was a sign of a new, difficult-to-reproduce issue. Not properly isolated dev environment, missing dependency, library version mismatch are only a few possibilities in the pool of problems which may be a root cause of not working setup on a different machine. To target such issues, people came up with app container idea.

It's been awhile, since Docker was introduced (according to Wiki, official release took place in 2013). We may say it is a mature project, which has been successfully used in production environment and has significantly impacted on Continuous Integration and Continuous Delivery processes. However, dockerization of applications lead some teams into troubles (I recommend classic read: [History of failure](https://thehftguy.com/2016/11/01/docker-in-production-an-history-of-failure/)). As with all concepts which gained community 'hype', there are a lot of people who just want to follow the new trends and jump into new technology as soon as it is possible. But sometimes, it is also good to re-think it twice and really go through pros and cons of the tools, which we want to incorporate into our project.

If you found yourself in the situation, that you considered Docker as the potential solution to your project, but you don't really have practical experience with it, I encourage you to go through the example I prepared. I hope that the article will help you to understand the concept hidden behind Docker and that given example can be used as a reference point in putting your application into containers.


## Example app: presentation of the application: architecture, files organization, screenshots

Let me start with the presentation of the application. As it was written in the intro, the goal was to develop a data server, collecting data from distributed data-providers (for instance some sensors) and present incoming values on the live chart. Below, you can see a screenshot of an application collecting data from two receivers:

[UI screenshot]

Before going into details, just one more graphic, presenting an architecture and data-flow logic:

[Architecture]

As presented in the image above, it may be noticed that the hearth of the application is DataServer. It is NodeJS hosted, JS application which is using NoSql (Mongo) database as a data storage. DataServer is responsible for listening on TCP port for new data providers, storing incoming data into database and providing data for plotting service (AngularJS app which is responsible for feeding the chart area on the webpage). 

DataProviders are (in case of presented application, for demo purposes) fake services which generates some 'random' data and send them to the DataServer. In fact, any application (no matter the platform and chosen technology) could be a provider, as we are using standard TCP/IP socket connection. The only requirement would be sending _introduction_ message (`IntroduceYourself` method) and then send the data in a proper format via socket on port 1337.

User Interface is a AngularJs application, where the service is responsible for presenting received data from the server and refreshing plot area with incoming values. It uses plotly.js library for charts and bootstrap for styling.

### Project organization

Before diving into containerization, let's have a look at files structure in the project:

[ Files tree view ]
In the root folder we can see standard NodeJS app files. `Package.json` is responsible for defining dependencies and standard behavior of `build` and `install` commands. The only uncanny thing, which is probably worth explaining is the definition of `Build` command:
`"build": "babel src -d dataPresenter/scripts"`
It is a transpilation request for the files written in `/src` directory and copying an output to `/dataPresenter/scripts`. The reason for that is the fact, that the application have been written in the beginning of 2016, when IE browser had not yet supported ecmascript6, whereas it was simply more convenient to use newer standard and transpile the code to fully supported ES2015. Even though, there wouldn't be any issue using ES6 sources in most of the browsers now, for presented article, it may still have some educational value, as it adds an additional step to container definition. 

Directory `/src` contains ES6 js sources, which are transpiled and moved to `/dataPresenter/scripts/` dir. 

Directory `/dataPresenter/scripts/` contains all the needed files to start the application. 


## Containerizing application: Docker and Docker-Compose: setup, build and deploy.

Before diving into the fun part (preparing config files and setting up containers), let's try to answer the question: does using Docker make any sense in this example? Well... Initially, when this application was developed, it was not containerized and it still worked just fine. But even for this simple app, we see that there are at least a few dependencies: NodeJS, Node modules, MongoDB, AngularJS, various number of data-providers with separate configuration, various communication ports etc. Each of the component would have to be separately configured per testing, staging and production environment, per each developer/QA's team member etc. As the system would grow, we'd need to extend our `getting started` document so that newcomers to our team, would know how to set up their environment. On top of that, we wouldn't have proper isolation between started processes and any out-of-the-box solution for controlling them.

## Containers: FAQ with links.

1. What is Docker?
- [Wiki - pretty straightforward explanation of the concept](https://en.wikipedia.org/wiki/Docker_(software))
- [docker.com - nice charts and visualizations of the concept](https://www.docker.com/resources/what-container)
- [opensource.com - includes link to YT presentation, also worth watching](https://opensource.com/resources/what-docker)

2. What is Docker-Compose?
- [docker.com - basic concept and full documentation](https://docs.docker.com/compose/overview/)
- [medium.freecodecamp.org - nice recipe for docker-compose file](https://medium.freecodecamp.org/the-ups-and-downs-of-docker-compose-how-to-run-multi-container-applications-bf7a8e33017e)

3. What is the difference between Virtual Machine and Container? 
- [devops.com - simple overview](https://devops.com/docker-vs-vms/)
- [stackoverflow.com - as usual, place of interesting discussions](https://stackoverflow.com/questions/16047306/how-is-docker-different-from-a-virtual-machine)

4. What is DockerHub?
- [searchitoperations.techtarget.com - short article explaining the topic](https://searchitoperations.techtarget.com/definition/Docker-Hub)
- [docker.com - the source of knowledge in this case](https://www.docker.com/products/docker-hub)

5. Docker image vs Docker container
- [shellhacks.com - comparison and clear explanation](https://www.shellhacks.com/docker-image-vs-container/)
- [codefresh.io - I appreciate gifs in that article](https://codefresh.io/docker-tutorial/hello-whale-images-vs-containers-docker/)

6. Should I use Docker?
- [linode.com - list of pros for Docker](https://www.linode.com/docs/applications/containers/when-and-why-to-use-docker/)
- [airpair.com - another list with Docker advantages](https://www.airpair.com/docker/posts/8-proven-real-world-ways-to-use-docker)

7. Why shouldn't I use Docker?
- [channelfutures.com - list of Docker's weak points](https://www.channelfutures.com/open-source/when-not-to-use-docker-understanding-the-limitations-of-containers)
- [theftguy.com - mentioned earlier: History of failure](https://thehftguy.com/2016/11/01/docker-in-production-an-history-of-failure/)
