# SWE 573 / Project Requirements Document - CommunityC 
***
## 1. About CommunityC Project
***
![](https://github.com/eermis1/SWE573/blob/master/UML_Final/Community.JPG)

The purpose of the project is about building a web community platform where people can share
their ideas, experiences or hobbies or just visiting the others. From this point of view the project
can be thought as Reddit or a developed version of Ekşi Sözlük. For the detailed view of its
functional and non-functional requirements please see the following requirements session

## 2. Functional Requirements
***
### 2.1. Sign In & Login / Logout Process
* 2.1.1. Visitors shall be able to sign up with their  username, name, surname, e-mail address, age and gender.
* 2.1.2. Users shall be able to login by entering their e-mail address and password.
* 2.1.3. Users shall be able to reset their password by using their e-mail address.
* 2.1.4. Users shall be able to log-out from the system
* 2.1.5. System shall be able to reject sign-in attempts with username or e-mail that already in use
### 2.2. Content Management
#### Content Create
* 2.2.1. All users shall be able to build/create new communities.
* 2.2.2. Community builders shall be able to determine the **community name**, **community description** and **community semantic tag** when they created a new community.
* 2.2.3. All users shall be able to join a community.
* 2.2.4. All users shall be able to create new post type under any community.
* 2.2.5. A Primitive/Default post type shall be automatically assigned to communities to enable users to create post types without defining detailed post labels. 
* 2.2.6. Primitive/Default post type shall contain **"post title"**, **"post description"**, **"post semantic tag"** 
* 2.2.7. All users shall be able to create new post types by adding additional post labels to primitive post type. 
* 2.2.8. Additional post labels shall be able to store **"URL", "image", "video", "audio", "text", "number", "date/time", "geo-location" and "e-mail"**
* 2.2.8. All users shall be able to define whether a additional post label is required or not
* 2.2.9. All users shall be able to add post to any post type under any community.
* 2.2.10. Primitive/Default post type can not be deleted.
#### Content Edit
* 2.2.11. A community can be edited by only its builder.
* 2.2.12. A post type shall be edited by only its builder.
* 2.2.13. A post can be edited by only its builder.
#### Content Delete
* 2.2.14. A community can be deleted by only its builder.
* 2.2.15. A post type shall be deleted by only its builder.
* 2.2.16. A post can be deleted by only its builder.
#### Semantic Tag
* 2.2.14. Semantic tag shall be connected to Wikidata. All users shall be able to fill the semantic tag label freely and then related Wikidata recommendations shall be shown to users. Users should be able to select either Wikidata suggestion or continue with typed one. 

## 3. Non - Functional Requirements
***
* 3.1. System shall be portable.
* 3.2. System shall store the user information safely to prevent attacks.

