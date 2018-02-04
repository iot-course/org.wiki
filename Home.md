## Course Outline
### Table of Contents

**Preamble**
  - [Prereqs](#prereqs)
  - [References](#references)
  - [Definitions and Principles](#principles-definitions)
  - [Core Patterns](#core-patterns)
  - [What you will learn](#will-learn)
  - [What you will NOT learn](#not-learn)
  - [Materials Required](#materials-required)


**Course Sections**
1. [Onboarding Developers](#developer-onboarding)
2. [Building IoT Infrastructure](#building-infrastructure)
3. [Onboarding the user and their device](user-onboarding)
4. [Notification System](#notifcation-system)
5. [Web Shop](#web-shop) (serverless e-commerce)

----
<a name="prereqs"></a>
### Prereqs 🛑

- Intermediate React experience
- Intermediate Node JS experience
- AWS Account
- Basic knowledge of electronics and circuits
- Basic knowledge of  GraphQL
- Basic knowledge of git and continuous integration
- Basic knowledge of TDD and BDD
- Willingness to read documentation and specifications throughout the course

<a name="references"></a>
### References
- Making Embedded Systems by Elecia White
- Real-time Operating Systems by James Cooling
- Node JS Design Patterns by Mario Casciaro
- Serverless Architectures by Peter Sbarski
- React Design Patterns and Best Practices by Michele Bertoli

<a name="principles-definitions"></a>
### Principles and Definition

##### Definition of an IoT Product:
> Sensors or actuators that send and receive data (respectively), usually to a user interface.


##### Principles:

- Use abstractions when they empower you, not when they slow you down or make you lazy. However, make sure to understand the mechanism behind the abstraction.

  Useful when an abstraction...
    - Creates a layer that allows your source code to target multiple platforms (avoiding vendor lock-in)
    -  Has elegantly solved a critical problem for everyone, while implementing it yourself would add time and effort that creates no benefit to you as an engineer or the product.


- Unapologetically Product-Centric: This is why you get paid. Most code (including state management) will be centralized on the front end, in order to more quickly and efficiently give the customer what they want.

- Employ Sandboxing: "A sandbox is a testing environment that isolates untested code changes and outright experimentation from the production environment or repository, in the context of software development including Web development and revision control."

- Architect a system so that junior developers can contribute largest percentage of the codebase possible.


<a name="core-patterns"></a>
### Core Patterns
  - Facade
  - Pub/Sub
  - Higher Order Components

<a name="will-learn"></a>
### You will learn...
- Core technical skills like onboarding consumers (connecting device to their local wifi)
- Fundamental patterns to scale and manage your systems
- To apply engineering principles to problem solving
- To work as if you were at an actual IoT company
- To build APIs for junior JS developers, e.g., bridges for React Native using Kotlin or for the RTOS using C

<a name="not-learn"></a>
### You won't learn...
- To create industrial IoT products using cellular networks
- Advanced Embedded C or any swift
- Analog circuits, electronics, digital signals processing

<a name="materials-required"></a>
### Materials Required
  - esp8266
  - led
  - breadboard
  - jumper cables

<br/>

---

## Course Sections

<a name="developer-onboarding"></a>
### 1. Developer Onboarding

#### TODO

  - docs  
    - [ ] cloudcraft
    - [ ] graph-*I*-QL
    - [ ] storybook

<a name="building-infrastructure"></a>
### 2. Building the Infrastructure 👷‍

<a name="user-onboarding"></a>
### 3. Feature: User Onboarding 🚉

<a name="notification-system"></a>
### 4. Feature: Notification System 🔔

<a name="web-shop"></a>
### 5. Feature: WebShop💰

<a name="deployment"></a>
### 6. Feature: Deployment 🚀
