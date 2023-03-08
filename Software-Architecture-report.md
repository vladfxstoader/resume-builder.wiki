LinkedIn Crawler is a tool used to generate resumes by gathering information from the user’s LinkedIn profile. There are three templates he can choose from. 

On one hand, in terms of software architecture, we divided the project in two main parts:

# Backend

It is designed to follow the ONION architecture, thus dividing all the components and entities into separate layers which don’t communicate with each other. Therefore, we start with the Domain layer - where all the database’s entities are created and modeled, then we move on to the Application layer - which incapsulates the business logic of the application, view models, and interfaces whom are lastly implemented in the Infrastructure Layer.

Moreover, to ensure the modular structure of the application, the Mediator pattern comes into play. This pattern has a very basic but powerful principle called "Separations of Concerns", meaning that no component communicates with another during runtime. This approach enables us to have our product up and running even if a service goes down for any reason, meaning the end user can still use the application but in a limited manner.

# Frontend

There are separate components for the functionalities of the application, whose names suggestively explain their purpose: homepage, login, register, confirming the email address, first resume template, second resume template, third resume template, adding projects to the resume, page not found error. We also have a separate component in which we perform the unit testing for the resume templates.

On the other hand, our project’s software qualities include:

* Security - it has a login/register system and has access only to the public information on the LinkedIn
* Accessibility - it can be used by anyone due to its intuitive interface
* Availability - it can be used at any time
* Compatibility - it can be used on any device that has a web browser installed
