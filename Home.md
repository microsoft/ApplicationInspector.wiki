# Welcome to the Application Inspector wiki!

## Application Inspector Public Alpha Is Now Available 
The project is well underway with basic functionality but is undergoing additional improvements to UI and rules in some cases to achieve the highest accuracy and to increase breadth.

## Why Application Inspector	

Modern applications rely heavily on software written outside of your company which comes with risks.  Application Inspector can help you identify interesting characteristics of an application by examining source code.  While other tools play an important role in automating detection of vulnerabilities but what about just answering the question what is in it?  Like say, a string library with an outbound network connection?  A well constructed and hidden backdoor can go undetected by a tool that is only looking for poor security programming practices because it doesn’t look at context at a feature level.

# Core Features
* Characterizing key features of source code
* Detecting sudden feature changes in project versions
* Mapping detected features to security requirements
* True/false testing if specific features are present or not

# Example Characteristics/Features Detection
## Control Flow
* Dynamic Code Execution
* Process Management
## Cryptography
* Encryption
* Hashing
* Secrets
* Randomization
## OS Operations
* File System
* Environment Variables
* Network Operations
* User Accounts
## Data
* JSON/XML
* Object Serialization
* Secrets / Access Keys
* Sensitive Data
* SQL / ORM
## Frameworks
* Development
* Testing
* Dependencies
## Service Providers
* Cloud Services
 
# Typical users
* DevOps Engineers - View source code characteristics at a feature level to determine if a component contains only what is expected.  Use to compare and find alternates to identify sudden and unexpected feature changes of significance.
* IT Security Auditors - Evaluate risk presented when third-party software is included in solution source.

# How to Run Application Inspector

## Overview
The application is a client .NET tool that does not require elevated privilege's.  To run, simply use the standard dotnet command line to invoke i.e. dotnet ApplicationInspector.dll <command><options> or if you are on Windows ApplicationInspector.exe.  See readme or more. Application has built-in help.  There is no local database or network post from the application.  HTML report option may reference online stylesheet libraries.

### The basic steps for running are: 
1. Download a component in compressed or uncompressed formats
2. Run ApplicationInspector pointing at the component source code and use the target command and report format options.

