Docker is the defacto toolset for all development components of Project Kubo and is heavily used for the CI/CD pipeline.

Docker is a great way to provide consistent development environments. It will allow us to run each of our services and UI in a container. We’ll also set up things so that we can develop locally and start our dependencies with one docker command.

The first thing we want to do is dockerize each of our applications.

### Prerequisites
To complete this section, you will need:
 - Docker installed on your development machine. You can download and install Docker Desktop from the links below:
   - Docker Desktop for Mac
   - Docker Desktop for Windows
 - Git installed on your development machine.
 - An IDE or text editor to use for editing files. I would recommend VSCode/Sublime Text

### Fork the Code Repository
The first thing we want to do is download the code to our local development machine. All repository in the development pipeline has been dockerized, so all you need to do is pull it into your machine and build it.

Let’s do this using the following git command for houseafrica/kubo-core:

`git clone git@github.com:houseafrica/kubo-core.git`

### Build Docker Image
**Windows Users**: check the directory structure of the cloned repository to find a file called `pull-docker.bat`.
If this file exists and you have docker in your path, execute it and will pull the latest build of the project for you.

**Other users**: If the above method does not work or you are not running windows, execute the command below in your terminal

`docker build -t <repo-name-here>-dev .`

Remember to replace <repo-name-here> with the correct repository name, i.e: kubo-core.

Now that we have our image built,  let’s run it as a container and test that it’s working by executing the file `run-docker.bat`