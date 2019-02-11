This is the first meeting of the development team which we started the project that was proposed to us. A decentralized chat using SOLID.
People present in this meeting:
- Enol García González
- Andres Casillas García
- Tomás Argüelles Di Renzo
The topics to be discussed are:
1. Sharing of information that team members have researched in these weeks
2. Choice of languages, frameworks and other technologies that will be used
3. Starting the first steps about to prepare the requested documentation

# Sharing of information
In [this link](https://github.com/solid), you can see almost all the SOLID related information. Solid defends the decentralized web through what is known as linked data. This means that each person has their personal information on their own, and no one else can access it; the rest of people who access their public or shared information will get it using linked data, a link that indicates where the data is located.
The data of each user is stored in their personal's POD, which is accessed using WebID. However, while we have been researching in this field, we realized that it is not necessary to ban the access. Inrupt, the start-up which manages SOLID offers two libraries which allow us to authenticate the users and make writings and readings in their POD; These two libraries are Solid Auth Client and rdflib.
There are two more projects on GitHub that can help us to take ideas and to guide us on how to develop the app:
- [Solid Inbox](https://github.com/solid/solid-inbox)
- [Solid Zagel](https://github.com/solid/solid-zagel)
Messages must be communicated encrypted to ensure security. We have proposed a hybrid encryption between asymmetric and symmetric encryption, but it should be discussed in future meetings. The idea that resides is to encrypt the messages with a symmetric key and send that key along, with the link of the message, all encrypted using an asymmetric key to the recipient.

# Choice of technologies to use
The repository which we were given access was initialized with a base project using Spring Boot. However, after reviewing the libraries and examples we have found on the internet, we believe that the best option is to program in TypeScript using the Angular framework. We can take advantage of a large part of the code that is offered to us on the internet using this way, and find support from a larger community of users that use Angular and JavaScript to develop SOLID.

# Documentation
One of the requirements of the development is to document it using the template [arc42](https://arc42.org/) with [AsciiDoc](http://asciidoc.org/) format. I leave the downloads of the templates in [English](https://github.com/arc42/arc42-template/raw/master/dist/arc42-template-EN-withhelp-asciidoc.zip) and [Spanish](https://github.com/arc42/arc42-template/raw/master/dist/arc42-template-ES-withhelp-asciidoc.zip), with help in the documentation.
The sections that this documentation should deal with are:
1. Introduction and Goals
2. Architecture Constraints
3. System Scope and Context
4. Solution Strategy
5. Building Block View
6. Runtime View
7. Deployment View
8. Concepts
9. Design Decisions
10. Quality Scenarios
11. Technical Risks
12. Glossary
Until the design is clearer, we will begin the documentation by developing points 1, 2 and 3. The introduction will be written by Tomás; the restrictions by Enol; and the scope by Andrés.