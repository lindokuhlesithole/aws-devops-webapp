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

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Launching an EC2 Instance](#launching-an-ec2-instance)
- [Setting Up VS Code Remote SSH](#setting-up-vs-code-remote-ssh)
- [Installing Java and Maven](#installing-java-and-maven)
- [Creating the Web Application](#creating-the-web-application)
- [Working with Remote - SSH](#working-with-remote--ssh)
- [Key Concepts Demonstrated](#key-concepts-demonstrated)
- [What I Learned](#what-i-learned)
- [Author](#author)

---

## Overview

I built a cloud-based development environment from scratch, launching an EC2 instance, connecting to it remotely via VS Code with Remote - SSH, installing a Java development toolchain, and creating a Java web application using Maven archetypes. This project is the foundation of a full CI/CD pipeline -- it sets up the compute layer that will later integrate with GitHub, CodeArtifact, CodeBuild, CodeDeploy, and CodePipeline.

**What this project demonstrates:**
- Provisioning and configuring Amazon EC2 instances
- SSH key-based authentication and security hardening
- Remote cloud development using VS Code Remote - SSH
- Installing and configuring Java (Amazon Corretto 8) and Apache Maven
- Creating Java web applications using Maven archetypes
- Understanding security groups, key pairs, and file permissions

**Timeline:** 1 day. Most of the time was spent on environment setup and remote connection configuration. The real learning curve was configuring SSH key permissions, setting up VS Code Remote - SSH, and troubleshooting the initial connection.

---

## Architecture

```
Local Machine (VS Code)
    |
    | SSH (Port 22)
    v
Amazon EC2 Instance (Amazon Linux 2)
    |
    |-- Amazon Corretto 8 (JVM)
    |-- Apache Maven (Build Tool)
    |-- nextwork-web-project/
    |       |
    |       |-- src/main/webapp/index.jsp
    |       |-- pom.xml
    |       |-- WEB-INF/web.xml
    |       |
    |       | mvn clean package
    |       v
    |   nextwork-web-project.war
    |
    v
Tomcat Servlet Container (deployment target)
```

**Architecture Components:**

| Component | Purpose |
|-----------|---------|
| **Amazon EC2** | Virtualized compute environment for development and hosting |
| **VS Code + Remote - SSH** | Local IDE connected to remote cloud filesystem |
| **Amazon Corretto 8** | Production-ready OpenJDK distribution by AWS |
| **Apache Maven** | Build automation, dependency management, packaging |
| **SSH Key Pairs** | Cryptographic authentication (no passwords) |
| **Security Groups** | Firewall rules restricting access to My IP only |

---

## Launching an EC2 Instance

I provisioned an EC2 instance (Amazon Linux 2) to act as my cloud-based development machine. This instance is the core of the compute layer for the entire DevOps workflow -- all future steps (code writing, artifact building, deployment) happen on this machine.

**Configuration:**
- **AMI:** Amazon Linux 2 (supports Java, Maven, and AWS DevOps tools)
- **Instance Type:** t2.micro (sufficient for development workloads)
- **Region:** eu-north-1 (supports all AWS services needed for the CI/CD pipeline)
- **Key Pair:** RSA .pem format for SSH authentication
- **Security Group:** Port 22 (SSH) restricted to My IP with /32 CIDR block

**Why SSH key-based auth:** The private key (.pem) stays on my local machine. The public key is stored in `~/.ssh/authorized_keys` on the EC2 instance. When I connect, SSH verifies the key pair match. No passwords, no brute force attacks.

**Security hardening:** I used `icacls` to lock down the .pem file permissions:
```powershell
icacls my-keypair.pem /reset
icacls my-keypair.pem /grant:r my-username:R
icacls my-keypair.pem /inheritance:r
```
SSH won't accept a private key that is readable by anyone else -- this is a critical security check.

---

## Setting Up VS Code Remote SSH

VS Code with the Remote - SSH extension becomes a local panel to a remote workstation in the cloud. The entire EC2 filesystem mounts into my local workspace -- I can browse directories, open files in tabs, get syntax highlighting and IntelliSense, all as if the files were local.

**What I configured:**
1. Installed the Remote - SSH extension in VS Code
2. Added SSH host configuration to `~/.ssh/config`:
```
Host my-ec2-instance
    HostName ec2-16-171-159-71.eu-north-1.compute.amazonaws.com
    User ec2-user
    IdentityFile ~/DevOps/my-keypair.pem
```
3. Connected via "Connect to Host" -- the remote filesystem populated in the Explorer pane instantly

**The moment it clicked:** I expected lag, file transfer delays, or a degraded IDE experience. Instead, the directory structure appeared instantly, JSP files got syntax highlighting, IntelliSense worked perfectly, and saving files wrote directly to the remote instance. My local machine became just an extension of a cloud workspace.

---

## Installing Java and Maven

I installed Amazon Corretto 8 (AWS's production-ready OpenJDK) and Apache Maven to create the build environment.

**Why Maven:** It automates the entire build lifecycle. I don't manually hunt down JAR files or resolve version conflicts. Maven handles downloading dependencies from central repositories, compiling source code, running tests, and packaging everything into a standardized WAR file. For the CI/CD pipeline I'm building, Maven is essential because it provides reproducible builds -- any developer or automation tool can clone the repository and run `mvn clean package` to produce the same artifact.

**Why Java:** The web application compiles to bytecode that runs in the JVM, making it portable across my EC2 environment, containers, or production servers without recompilation. Maven itself is a Java-written tool and requires the JVM to execute.

```bash
# Install Amazon Corretto 8
sudo yum install -y java-1.8.0-amazon-corretto-devel

# Install Apache Maven
sudo wget http://repos.fedorapeople.org/repos/dchen/apache-maven/epel-apache-maven.repo -O /etc/yum.repos.d/epel-apache-maven.repo
sudo sed -i s/\$releasever/6/g /etc/yum.repos.d/epel-apache-maven.repo
sudo yum install -y apache-maven

# Verify installations
java -version
mvn -version
```

---

## Creating the Web Application

I used Maven's webapp archetype to scaffold the entire project structure in one command:

```bash
mvn archetype:generate \
  -DgroupId=com.nextwork.app \
  -DartifactId=nextwork-web-project \
  -DarchetypeArtifactId=maven-archetype-webapp \
  -DinteractiveMode=false
```

This generated:
- `pom.xml` -- Project Object Model with build configuration
- `src/main/webapp/index.jsp` -- Landing page
- `src/main/webapp/WEB-INF/web.xml` -- Deployment descriptor
- Complete Maven directory structure

I then edited `index.jsp` through VS Code Remote - SSH, replacing the template with a custom greeting message. The save wrote directly to the remote instance -- no file transfers needed.

**The project structure:**
```
nextwork-web-project/
├── pom.xml
└── src/
    └── main/
        ├── resources/
        └── webapp/
            ├── index.jsp
            └── WEB-INF/
                └── web.xml
```

**Build the WAR:**
```bash
cd nextwork-web-project
mvn clean package
# Target: nextwork-web-project.war (deployable to any servlet container)
```

---

## Working with Remote - SSH

The Remote - SSH extension doesn't just give me a terminal -- it transforms VS Code into a full IDE for remote development:

| Feature | How It Works |
|---------|-------------|
| **File Explorer** | Remote directory tree browsable in the sidebar |
| **Syntax Highlighting** | JSP, HTML, Java files highlighted as if local |
| **IntelliSense** | Code completion, error detection for remote files |
| **Integrated Terminal** | Runs commands directly on the EC2 instance |
| **File Saving** | Writes directly to remote filesystem (no transfers) |

**Comparison: Terminal SSH vs Remote - SSH:**

| | Terminal SSH Only | VS Code Remote - SSH |
|---|---|---|
| File Editing | nano/vim in terminal | Full IDE with tabs, highlighting |
| File Navigation | cd/ls commands | Graphical file explorer |
| Code Intelligence | None | IntelliSense, error detection |
| Productivity | Low | High |

---

## Key Concepts Demonstrated

### SSH Key-Based Authentication
Public-private key cryptography for secure, passwordless login. The private key never leaves my local machine. The public key is stored on the server. Authentication works by proving I possess the private key that matches the public key.

### Security Groups as Firewalls
Security groups act as virtual firewalls at the instance level. I configured mine to allow SSH (port 22) only from My IP address (/32 CIDR). This means even if someone has my key pair, they can't connect from a different network.

### Remote Development Workflow
The paradigm where all computation, storage, and builds happen in the cloud, but I retain full IDE productivity locally. VS Code becomes a thin client to a powerful cloud workstation.

### Maven Build Lifecycle
Maven follows a declarative approach where `pom.xml` defines the project structure, dependencies, and build configuration. Running `mvn clean package` triggers a standardized lifecycle: validate, compile, test, package. This reproducibility is why Maven is the backbone of Java CI/CD pipelines.

### Maven Archetypes
Predefined project templates that generate complete project structures. Instead of manually creating directories and configuration files, one command scaffolds everything. This is the Java equivalent of `create-react-app` or `django-admin startproject`.

---

## What I Learned

**SSH is more than just a connection tool.** Understanding key permissions, CIDR blocks, and the authentication handshake taught me why cloud security starts at the network layer. The `icacls` permission issue -- SSH rejecting a world-readable key -- was frustrating but cemented the principle of least privilege.

**Remote development is the future.** The seamless way VS Code Remote - SSH mounted the entire EC2 filesystem changed how I think about development environments. My local machine is just a viewport -- all the heavy lifting happens in the cloud. This is the foundation of modern cloud-native development.

**Maven makes Java manageable.** Before this project, Java build tooling felt opaque. Now I understand that Maven's POM-driven approach eliminates the dependency hell that plagues manual Java development. The fact that `mvn clean package` produces the same artifact every time is why it's the standard for CI/CD.

**The 1-day timeline was the right pace.** Provisioning the instance took an hour. The real learning was in the SSH configuration, permission setup, and understanding how Remote - SSH bridges local and cloud. Rushing any of those steps would have meant gaps in understanding that would surface later in the pipeline.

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
