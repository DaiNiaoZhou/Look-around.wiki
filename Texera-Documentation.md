[https://github.com/Texera/texera](https://github.com/Texera/texera)

June 2019

Texera is an open-source system that allows users to formulate a data-analysis job as a workflow using a Web-based graphical user interface (GUI). 

## 1. Install packages:
#### 1. Install `Java 1.8` for running the backend engine of Texera
#### 2. Install `Maven` for managing the imported packages and building the project
* On Windows, follow this guide: [https://www.mkyong.com/maven/how-to-install-maven-in-windows/](https://www.mkyong.com/maven/how-to-install-maven-in-windows/)
* On Mac, first install Homebrew, then execute `brew install maven` in terminal.
* On Ubuntu, execute `apt-get install maven`.
#### 3. Install `Git` for installing the package from Github
#### 4. Install `Node.js` and `npm` (Install a LTS version instead of the latest. Currently it’s version 10.x)     
[https://nodejs.org/en/](https://nodejs.org/en/)

## 2. Install:
#### 1. Open a shell terminal and navigate to a directory where you want to install the Texera project.
#### 2. Clone the project from github by executing `git clone https://github.com/Texera/texera.git`

## 3. Start Texera:
#### 1. Open a command line and navigate to the cloned repository.
#### 2. Execute `cd core/` to navigate to the `core` directory and execute `mvn clean install -DskipTests` to build the project backend. This could take around 2 minutes to 6 minutes.
#### 3. In the core folder, execute `cd new-gui/` to navigate to the `core/new-gui` directory and execute `npm install` to install all the packages for the frontend. Then execute `npm run build` to build the frontend. This could take some time, roughly about 5 minutes.
#### 4. Execute `cd ..` to navigate back to the `core` directory and execute `java -jar web/target/web-0.1.0.jar server web/sample-config.yml` to start the Texera Web server.
#### 5. Open a browser and access `http://localhost:8080`.