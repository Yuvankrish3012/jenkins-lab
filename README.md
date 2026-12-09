# Jenkins Lab

A small Java/Maven project for experimenting with Jenkins CI. The sample application prints a build-pipeline message, making it easy to verify checkout, compilation, and execution.

## Prerequisites

- JDK 21
- Apache Maven 3.6+
- Jenkins with JDK 21 and Maven tools configured

## Build and run locally

```bash
mvn clean package
java -cp target/classes HelloWorld
```

Expected output:

```text
Hello from Jenkins CI Pipeline!
```

The Maven project uses `src` as its source directory and targets Java 21.

## Jenkins pipeline example

```groovy
pipeline {
    agent any
    tools {
        jdk 'JDK 21'
        maven 'Maven'
    }
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Build') {
            steps { sh 'mvn clean package' }
        }
        stage('Run') {
            steps { sh 'java -cp target/classes HelloWorld' }
        }
    }
}
```

Configure the tool names to match your Jenkins installations. Add a `Jenkinsfile` to version the pipeline alongside this project.

## Project layout

```text
jenkins-lab/
├── pom.xml
├── src/
│   └── HelloWorld.java
└── README.md
```

## License

No license is currently specified.
