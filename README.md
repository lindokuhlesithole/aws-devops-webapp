<h1 align="center">Set Up a Web App in the Cloud</h1>

<p align="center">
  <img src="https://img.shields.io/badge/AWS-EC2-FF9900?style=for-the-badge&logo=amazon-aws&logoColor=white" alt="AWS EC2" />
  <img src="https://img.shields.io/badge/VS%20Code-Remote%20SSH-007ACC?style=for-the-badge&logo=visual-studio-code&logoColor=white" alt="VS Code Remote SSH" />
  <img src="https://img.shields.io/badge/Java-8-007396?style=for-the-badge&logo=java&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Apache%20Maven-C71A36?style=for-the-badge&logo=apache-maven&logoColor=white" alt="Maven" />
  <img src="https://img.shields.io/badge/SSH-Secure%20Shell-000000?style=for-the-badge&logo=gnu-bash&logoColor=white" alt="SSH" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/AWS%20Solutions%20Architect-Professional-FF9900?style=for-the-badge&logo=amazon-aws&logoColor=white" alt="AWS SA Pro" />
  <img src="https://img.shields.io/badge/AWS%20Security-Specialty-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=FF9900" alt="AWS Security" />
</p>

---

# Set Up a Web App in the Cloud

**Project Link:** [View Project](http://nextwork.ai/projects/aws-devops-vscode)

**Author:** Lindokuhle Sithole  
**Email:** sitholelindokuhle371@gmail.com

---

## Set Up a Web App Using AWS and VS Code

![Image](http://nextwork.ai/fulfilled_turquoise_beautiful_bear/uploads/aws-devops-vscode_7a1de541)

---

## Introducing Today's Project!

On this project, I will start by creating an EC2 instance, connecting to it remotely using VS Code and configuring a Java development environment in order to create a simple web application.
Today marks the beginning of the DevOps Challenge, in which I am setting up the compute layer of my CI/CD pipeline. My EC2 instance will act as my remote development machine, where I can create, build and test my code. In order to do that, I will be installing Java and Maven, in order to compile and package my application, and then work on my files using VS Code remote SSH.
At the end of this process, I will have a live web application on an EC2 instance, which is the first piece in order to link with GitHub, CodeArtifact, CodeBuild, CodeDeploy and CodePipeline.

I'll work on the next assignment tomorrow.
It was all about setting the foundation today – making sure that the EC2 instance is up and running and that the first web application is created. I need time to digest what happened today and get my environment ready for integrating the GitHub repository and configuring the CI/CD workflow. Besides, I spent most of my time looking at console outputs and the VS Code tabs. Therefore, tomorrow will be a new beginning. See you in Part 2.

I performed this project today because remote cloud development is the basis of DevOps and I need to set up that environment prior to implementing the CI/CD pipeline.
The result of this project is the set up of my cloud development workstation, which consists of the Java and Maven enabled EC2 instance accessed via VS Code Remote - SSH. Without this environment I will have no place to develop my application, no way to compile/build it, and nowhere to host it remotely. Any further project of this challenge (GitHub, CodeArtifact, CodeBuild, CodeDeploy, and CodePipeline) relies on having this instance set up and configured.
Moreover, I need to practice with SSH keys and Security Group configuration. They are part of the day-to-day job of a cloud developer and if I have the basics down, then the whole rest of the challenge will be about pipeline implementation.

### Key tools and concepts

The critical components that made up the solution were Amazon EC2, VS Code with Remote - SSH, Apache Maven, and Amazon Corretto 8. The first one offered the virtualized compute solution. The second component connected my local IDE to the cloud-based filesystem, allowing me to edit files directly on the remote machine. The last two managed the build process and provided a JVM runtime respectively.
SSH key-based login, security groups with access restricted by IP addresses, public DNS resolving, and Maven archetypes for bootstrapping projects were the most important concepts. In addition to learning the technologies, I realized the importance of the remote development approach, which involves keeping all computation, storage, and builds happening remotely but being in control of it all via the local IDE.

### Project reflection

It took me about 1 day to complete this project, with most of that time spent on environment setup and remote connection configuration.
Provisioning the EC2 instance and installing Maven and Corretto 8 was straightforward — maybe an hour. The real learning curve was configuring SSH key permissions with icacls, setting up VS Code Remote - SSH, and troubleshooting the initial connection. Once the remote workspace mounted and the file explorer populated with my cloud instance's directory tree, everything else moved fast.
Generating the web app with Maven archetypes took minutes. Editing index.jsp in VS Code felt instant because the remote filesystem was mounted locally. The longest part was understanding why the security group needed My IP, why .pem permissions had to be locked down, and how Remote - SSH bridged my IDE to the server. That knowledge made the day worth it.

One thing that I did not expect was the seamless way that the VS Code Remote - SSH extension mounted the entire EC2 file system into the local workspace.
Initially, I had expected that there would be delays associated with transferring files across from the cloud infrastructure to my local machine, lag when working on the code due to some latency, or degradation of IDE experience. On connecting, however, the directory structure of the cloud instance appeared in the explorer pane, the JSP and Java files received syntax highlighting and IntelliSense functioned like it should have if the files were on my machine, and I could navigate and make changes to the files without any need to transfer anything manually.
This was an eye-opening experience. The local machine becomes just an extension of a cloud workspace, where everything from processing to storage takes place on the cloud infrastructure but without compromising on the productivity gained from a full IDE experience on the desktop.

---

## Launching an EC2 instance

### What I did in this step

At this point, I will start an EC2 instance that will act as my cloud-based development machine where the web application will be developed and hosted.
I will configure a virtual server using the appropriate Amazon Machine Image, instance type, and storage to support Java and Maven. Moreover, I will set up a key pair that will allow me to connect to my instance without having to use any password. Furthermore, I will also configure the network settings, security groups, and VPC in order to ensure that my instance will be accessible from my local computer.
The EC2 instance represents the core component of the compute layer of the entire DevOps workflow. All future steps such as code writing, artifact building, and deployment will be performed on this very instance.

I intend to set up an EC2 instance, which will be used to develop a development workbench to host, compile, and execute my web application during the DevOps Challenge.
EC2 enables me to obtain virtual compute instances that can be accessed from any location remotely, thus not requiring a physical server. I require an environment to enable me to install Java, Maven, and develop my web application. By deploying in the region supporting all AWS services that will be used – CodeArtifact, CodeBuild, CodeDeploy, and CodePipeline – I will be ensuring that my CI/CD pipeline remains within the same regional boundary.
The instance will act as the execution environment to develop my web application.

![Image](http://nextwork.ai/fulfilled_turquoise_beautiful_bear/uploads/aws-devops-vscode_7852fbf3)

### I also enabled SSH

The term SSH means Secure Shell, which is basically a cryptographic network protocol used to create an encrypted tunnel between my computer and the EC2 instance.
Once I set up my security group to allow SSH connections from My IP with a /32 CIDR block, it meant that any connections on port 22 will be allowed only from my IP address. It means that only my computer can start an SSH session; otherwise, any other IP connecting to my port 22 will get blocked.
Authentication in this case works on a public key basis where my SSH client sends a private key from the my-keypair.pem file to the instance which verifies it using the public key available in ~/.ssh/authorized_keys.

### Key pairs

The key pair is the cryptographic certificate required to establish SSH access to my EC2 instance.
It is made up of two keys — one public and one private. The former is held by AWS and related to my instance, while the latter I receive from AWS and save on my local computer. Whenever I set up SSH connection, I send my private key to my server and it checks whether it matches my public key. In case it does, then I am authenticated and get access to my instance. 
The mechanism is based on asymmetric encryption, which means that I will not lose my credentials if someone tries to intercept my connection because the private key is stored only on my local computer. I used RSA algorithm to create my key pair in .pem file format, which is standard in EC2 SSH authentication. This private key is the only way to gain access to this particular instance, and therefore if I were to lose it, I could not regain access to my instance at all.

### Downloaded key pair file

The file that I received in my local machine is my private key of the EC2 key pair. It is a .pem file with the name my-keypair.pem.
This file holds the RSA private key that will be used by my SSH client to identify itself with the public key that resides on my EC2 instance. Without the above-mentioned file, it is impossible to create a secure connection between my machine and the EC2 instance. Since the file is the only credential to access the EC2 instance's shell, I put it in a new folder called DevOps on my desktop, along with recording the path of the file. Furthermore, the permission of the file must be very strict since the SSH will not accept the private key which is readable for everyone.

---

## Set up VS Code

### What I did in this step

At this stage, I am preparing my local development environment to control my EC2 instance from VS Code.
First, I am going to install VS Code and configure its terminal to connect via SSH to my cloud-based instance. As a result, I am going to have an IDE environment – with all features such as syntax highlighting, file browsing, and terminal capabilities – and my computation and code execution on the EC2 instance.
In addition, I am modifying file permissions of my my-keypair.pem file in order to make it accessible to me only. SSH is quite restrictive concerning file permissions and does not allow authentication for world-accessible keys. Changing permissions to either 400 or 600 is a mandatory step before establishing connection using the key within VS Code.

### What is VS Code?

VS Code is an open-source lightweight code editor by Microsoft that acts as my integrated development environment for this project.
What makes it so great is the fact that it is highly extendable; I can add different extensions for remote development via SSH, syntax highlighting, Git, and terminal capabilities. In my current project, I use VS Code to connect remotely via SSH to my EC2 instance. This gives me the ability to edit files, run commands from a terminal, and work with my project as if everything was running on my computer while in reality all the computations and code execution happen in the cloud.
Integrated terminal capability is what helps me achieve this — it allows me to run SSH commands, install Java and Maven, and compile my program all in one place without any need for another terminal window.

The whole development process is going to be carried out through my connection to the EC2 instance with the use of VS Code.
Using the integrated terminal, I am going to set up an SSH connection with my cloud-based server by using my my-keypair.pem key file that will grant me shell access without leaving the code editor. With the help of VS Code, I am going to code, configure files and write my application's files and Java code. The terminal will give me the possibility to install necessary packages such as Java and Maven, compile the application and execute build commands, but the execution environment will still remain on the EC2 instance.
In simple terms, VS Code becomes a kind of local panel to a remote workstation in the cloud.

![Image](http://nextwork.ai/fulfilled_turquoise_beautiful_bear/uploads/aws-devops-vscode_53d05e68)

---

## My first terminal commands

The first command that I executed in the terminal was cd into my DevOps folder where my-keypair.pem is located.
I opened up VS Code, opened a new terminal, and executed cd to move into the folder where my private key is located. This step was important because the file has to be accessible from my working directory. As the file was located on my Desktop, which is synced to OneDrive, I had to access it using OneDrive path and not the normal Desktop path.
Finally, I ran dir to list out the files in the folder and check if my-keypair.pem was there. The reason for doing this two-step process – navigations then listing out the files – is because I was going to set its permissions after verifying the presence of the key file.

### Updating file permissions

I have altered the file permissions via icacls command on PowerShell to have strict permission access for my my-keypair.pem private key file.
First, I ran the whoami command to get my username for the Windows operating system. After that, I issued three icacls commands to set the file permissions. These commands were the following: icacls my-keypair.pem /reset – to reset the current file permissions, icacls my-keypair.pem /grant:r my-username:R – to give read permission only to me, and icacls my-keypair.pem /inheritance:r – to deny any inheritances from the parent directory.
These settings have made it so that the private key file can be accessed for read permission only by me, which was necessary because SSH won't accept a private key that can be accessed by anyone else for the purposes of security.

![Image](http://nextwork.ai/fulfilled_turquoise_beautiful_bear/uploads/aws-devops-vscode_9328ada1)

---

## SSH connection to EC2 instance

### What I did in this step

This is the step in which I establish an SSH connection from my computer to the EC2 instance that I created, with the use of the my-keypair.pem private key that I got hold of previously.
I set up VS Code such that it opens a terminal session to a remote location that would be authenticated to the EC2 instance through port 22. The SSH client uses my my-keypair.pem private key, which the EC2 instance matches against the public key available in its authorized_keys file. All traffic once the authentication process is completed is then encrypted in transit.
This provides me with access to the command line interface of my cloud machine, which will be used in installing Java and Maven, creation of the web application, and configuration of the development environment. Without an SSH tunnel such as this one, I would have no way to reach out to the EC2 instance.

### Connecting to EC2

I accessed my EC2 instance through SSH command-line access with my private key and public IPv4 DNS of my instance from the terminal of my VS Code.
In order to access my EC2 instance through ssh, I used -i switch that directs SSH command to read my my-keypair.pem file. This is my identity file for authentication using public key. Additionally, I provided my username as ec2-user and my instance's Public DNS as the remote host. When I tried to log into my EC2 instance for the first time, SSH showed me the fingerprint of my server and asked me to confirm if it's correct, and I confirmed it by entering 'yes'.
The only way I could access my EC2 instance through SSH command was through setting proper permissions for my .pem file using icacls command. This is because SSH performs very strict permission check and does not allow any other user other than my own account to access this file.

### This command required an IPv4 address

The Public IPv4 DNS for the server is the hostname resolving to the public IP address of the EC2 instance in the internet.
DNS is a decentralized directory service that maps the human-friendly hostnames to numerical IP addresses. Connecting to the EC2 instance, I may use its raw IPv4 address, but AWS provides me with the hostname ec2-12-34-56-78.compute-1.amazonaws.com pointing to this address. It is constant during the lifespan of the instance and serves as my target when connecting through SSH.
The DNS record is publicly resolvable, i.e., any machine on the internet will be able to look up the record and get the public IP address of my EC2 instance. Unlike the private DNS record which is resolvable in the VPC only, this record is always resolvable in the internet. It is my starting point; otherwise, I have to track the public IPv4 myself, as it changes after the stop/start of the instance.

![Image](http://nextwork.ai/fulfilled_turquoise_beautiful_bear/uploads/aws-devops-vscode_e3069dca)

---

## Maven & Java

### What I did in this step

Here, I will be installing Apache Maven and Amazon Corretto 8 on my EC2 machine in order to create the Java development environment that would allow me to build web applications.
Apache Maven is a build automation tool used to compile source code, manage dependencies, and package an application in a format that can be deployed. Amazon Corretto 8 is a production-ready version of OpenJDK 8 developed by AWS with performance optimization and support for use in the cloud.
I am installing them because my current task involves creating a Java-based web application, and Maven requires a runtime environment for execution. After installation, I will be validating their presence by checking their versions to make sure that the toolchain is properly set up before proceeding with the application generation process.

### Why I'm using Maven

Maven is a build automation and dependency management software for Java programs.
This software follows a declarative approach where the Project Object Model acts as the central point. This is essentially an XML file named pom.xml which includes details such as the information about the project, dependencies, build plugins, and configuration of the output. The main reason why I need Maven is because when I execute Maven, it goes through this model, downloads all the necessary libraries, compiles the source code and packages the software as a JAR or WAR file.
Archetypes are predefined project templates provided by Maven that help create a project structure based on certain project types. In this particular project, I will be using a web app archetype to scaffold my application without having to create every folder.

The reason that I am using Maven in this project is because it automates the entire build process and resolves the dependencies for my Java web application.
This means that Maven is responsible for downloading all the necessary libraries from the central repositories, thus eliminating the need for me to search for the JAR files myself and resolve the versions. Furthermore, Maven will compile my source code, run the test cases, and create a packaged war file ready to be deployed on any servlet container. By utilizing Maven archetypes, I can create the entire structure of the project in one go.
In order to create the CI/CD pipeline, Maven is essential since it enables the creation of reproducible builds. Every developer or build tool will be able to clone the repository and execute the command mvn clean package and get the identical artifact.

### Why I'm using Java

Java is a statically typed and object-oriented language that is created with the concept of being able to run anywhere thanks to its write-once-run-anywhere approach.
In this case, the source code that is written by me in Java will be compiled to bytecode that will run inside the Java Virtual Machine. That is why my Java web application will be able to run on any machine that has the JVM, whether it is my EC2 machine, container or even production machine without recompilation.
In this case, Java serves as a runtime for my web application and Maven depends on it. Maven itself is a Java-written tool and in order to execute its lifecycle process, it requires Java to be installed on the machine together with JAVA_HOME environment variable to be configured.

For this assignment, Java is the language used because it is the runtime language used for both my web application and Maven.
The reason is that the web application is compiled into byte code that runs in the Java Virtual Machine (JVM), which makes the application portable to be executed in my EC2 environment, in a container, or in production servers without recompiling the code again. The version of Java chosen is Amazon Corretto 8 since it is a distribution maintained by AWS.
More importantly, Maven is built using Java and needs to use the JVM for dependency resolution, compiling source code, and building artifacts. Therefore, without the Java language available in my EC2 environment, with the variable JAVA_HOME set, I cannot start any build processes at all.

---

## Create the Application

### What I did in this step

In this stage, I am developing a Java-based web application by means of Maven archetypes within my terminal session running on the EC2 instance.
As Maven and Java are both successfully installed and confirmed to be functional, I shall execute the mvn archetype:generate command in combination with the maven-archetype-webapp archetype. This way I tell Maven to automatically generate the whole project structure including source files directories, resource files directories, WEB-INF directory with its content, as well as an example index.jsp file. All this would be done automatically by Maven without my need to create even one single folder or file manually.
After all the steps are performed, I will have a full-fledged project structure created, which will be the basis of my future web application deployment process within my CI/CD pipeline.

### Creating the Java web app

A Java web application was developed using the Maven archetype generate command that was run via the terminal on the EC2 machine.
The mvn archetype:generate command was used with various parameters where -DgroupId=com.nextwork.app was used for specifying the package namespace, -DartifactId=nextwork-web-project provided the name for the application being created, -DarchetypeArtifactId=maven-archetype-webapp specified that a web application archetype should be used, and -DinteractiveMode=false was used to ensure the commands were not run interactively. Maven fetched the required archetype from the central repository and used my custom parameters to instantiate it.
The above command resulted in the generation of all project files and folders such as the src/main/webapp directory, the WEB-INF directory and an index.jsp file, along with the pom.xml file.

### Installing Remote - SSH

Remote - SSH has been set up on my VS Code because using just the SSH terminal is not enough for me to get the productivity of a complete IDE while working on remote server files.
This plugin creates an SSH tunnel from my local VS Code to my EC2 instance, making the remote filesystem mountable in my local VS Code workspace. Hence, I am able to explore the project directory structure, open files in tabs, get syntax highlighting and IntelliSense support for Java and JSP, and run terminal commands, but in one place and that too, directly on the cloud server.
If I did not have Remote - SSH plugin, then the only way to work on those files through SSH terminal would have been by using the command line editor, i.e., either nano or vim.

### SSH configuration details

This is the file in which the connection parameters for the SSH protocol used by VS Code to establish the connection to my EC2 instance were defined.
There were three essential definitions in this file: Host and HostName were both defined as my EC2 instance’s Public DNS name — ec2-16-171-159-71.eu-north-1.compute.amazonaws.com — indicating that VS Code must establish an SSH connection from this host on the internet. User was defined as ec2-user, which is the standard username for connecting to the Amazon Linux operating system instances with sudo rights. The IdentityFile entry indicated the location of the .pem private key for my key pair on my computer, which was provided to the SSH client by VS Code.
These three definitions define a host definition, which allows me to connect to the EC2 instance directly through VS Code using the Connect to Host option.

![Image](http://nextwork.ai/fulfilled_turquoise_beautiful_bear/uploads/aws-devops-vscode_2939cf01)

---

## Create the Application

### Exploring the project structure

Using the file explorer in VS Code, it allowed me to see the complete directory structure of my nextwork-web-project mounted from my EC2 instance like any local workspace.
In the root directory, there was the pom.xml file — Maven's Project Object Model describing build and dependency information. In the src directory, there was the typical Maven structure, with a main folder that contained webapp containing the web-accessible files such as index.jsp, and webapp/WEB-INF containing web.xml file. There was also a resources directory for configuration files.
Using this graphical tree representation of the directory structure, it was easy to navigate from one file to another and use multiple tabs in VS Code while being able to view the structure of the project instantly without having to cd/ls through SSH.

The src directory is the root directory containing all sources for the Maven project. The Maven will compile and package all files inside this directory and its children into the artifact. This directory structure is predefined and required by Maven.
Under the src directory, we have webapp in the directory structure of src/main. It is the default Maven web application directory that stores all web-related resources such as HTML, CSS, JavaScript, JSP pages, and deployment descriptors WEB-INF. All files put into webapp will be included directly into the root of the created WAR file.
Src/main/webapp and src/main/resources are the two main content paths: webapp for client-side content and resources for backend configuration.

![Image](http://nextwork.ai/fulfilled_turquoise_beautiful_bear/uploads/aws-devops-vscode_45f91fd7)

---

## Using Remote - SSH

### What I did in this step

With this step, I will be establishing connection between VS Code and my EC2 instance using the Remote - SSH extension.
Even though my terminal SSH is granting me access to the command line, it is not enough to facilitate the required editing process efficiently, which is why I will use the Remote - SSH extension by setting up my instance public DNS and .pem file, as a result of which the remote server project directory will be opened right in VS Code. 
This way, I will get the opportunity to use all features of VS Code in terms of cloud instance, namely, navigate the files tree, have syntax highlighting for Java and JSP files, IntelliSense code completion and access to the integrated terminal – everything right on my EC2 instance files. I will use this connection to find and edit the index.jsp file in nextwork-web-project.

### Updating the web app

index.jsp is the default landing page of my Java web application, and it is a Java Server Pages document where HTML is mixed with Java code in order to create dynamic content.
Unlike an ordinary HTML file where static content can only be served to users and will not change, index.jsp is capable of executing Java code from the server before serving the response back to the client browser, meaning that it will generate dynamic content by considering user inputs, query parameters, session variables, and even database entries.
The use of the .jsp file extension is indicative of the fact that the servlet container passes this file to the JSP compiler in order to turn it into a servlet, allowing me to make some customizations to this document, including generating a personal message confirming that my web app is up and running.

index.jsp was edited via VS Code using the remote SSH connection to my EC2 instance that allowed full functionality of an IDE while working on the cloud-based file system.
The file was found by locating the file within the Explorer pane located within src/main/webapp directory and then editing the file using the editor. I replaced the Maven template content within the file with a custom HTML code containing a customized greeting message and confirmation message. Visual Studio Code highlighted the HTML code as well as the JSP directive to easily differentiate the structure.
After saving the changes made to the file via pressing the Ctrl+S keys, the dot symbol on the tab was removed. This indicated that the file was saved directly to the remote EC2 instance without any need for file transferring since the Remote – SSH connects the remote file system locally.

![Image](http://nextwork.ai/fulfilled_turquoise_beautiful_bear/uploads/aws-devops-vscode_7a1de541)

---

## Using nano

### Additional improvements

### Terminal vs IDE

### Verifying my work

---

---


## Author

**Lindokuhle Sithole** - *Cloud Engineer | Cloud DevOps Engineer | Cloud Security Specialist*

Based in Bremen, Germany. BSc Mathematical Science from the University of the Witwatersrand. 5x AWS Certified (Solutions Architect Professional, Security Specialty, CloudOps Engineer Associate, Solutions Architect Associate, Cloud Practitioner) plus CompTIA Security+.

- **LinkedIn:** [linkedin.com/in/lindokuhle-sithole-bb701b19a](https://www.linkedin.com/in/lindokuhle-sithole-bb701b19a)
- **GitHub:** [github.com/lindokuhlesithole](https://github.com/lindokuhlesithole)
- **Email:** sitholelindokuhle371@gmail.com

---

<p align="center">
  <b>Built by <a href="https://www.linkedin.com/in/lindokuhle-sithole-bb701b19a">Lindokuhle Sithole</a> - Cloud Engineer | Cloud DevOps Engineer | Cloud Security Specialist</b>
</p>
