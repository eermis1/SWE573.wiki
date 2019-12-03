# SWE 573 / Project Requirements Document - CommunityC 
***
## 1. About CommunityC Project
***
The aim of the project is to build a community web platform that allows to people to share their experiences, wishes and requests, hobbies or campaigns and its related documents such as videos, musics or photos. 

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
* 2.2.2. All users shall be able to join a community.
* 2.2.3. All users shall be able to create new post type under any community.
* 2.2.4. Primitive post labels shall be automatically assign
* 2.2.3. Primitive post type shall be automatically assigned to communities which do not contain any post type. Primitive post type shall contain field labels of **"post title"**, **"post description"**, **"post semantic tag"**
* 2.2.4. All users shall be able to create new post types by adding new post labels to primitive post type. 
* 2.2.5. Post labels shall be able to store **"URL", "image", "video", "audio", "text", "number", "date/time", "geolocation" and "e-mail"**
* 2.2.6. All users shall be able to define whether a post label is required or not
* 2.2.7. All users shall be able to add post to any post type under any community.
* 2.2.7. Primitive post can not be deleted.
#### Content Delete
* 2.2.10. A community can be deleted by only its builder.
* 2.2.11. A post structure shall be deleted by only its builder.
* 2.2.12. A post can be deleted by only its builder.
#### Semantic Tag
* 2.2.13. Semantic tag shall be connected to Wikidata. All registered users shall be able to fill the semantic tag label freely and related Wikidata recommendations shall be shown to users. Users should be able to select either Wikidata suggestion or continue with typed one. 

## 3. Non - Functional Requirements
***
1. System shall be portable.
2. System shall store the user information safely to prevent attacks.

