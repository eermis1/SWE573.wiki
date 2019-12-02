# SWE 573 / Project Requirements Document - CommunityC 
***
## 1. About CommunityC Project
***
The aim of the project is to build a community web platform that allows to people to share their experiences, wishes and requests, hobbies or campaigns and its related documents such as videos, musics or photos. 

## 2. Functional Requirements
***
### 2.1. Sign In & Login / Logout Process
* 2.1.1. Unregistered users shall be able to sign up with their name, surname, e-mail address, username, age and gender.
* 2.1.2. System shall be able to reject username & e-mail that are already in use in order to prevent duplicate users
* 2.1.3. System shall allow registered users to login with either e-mail and password or username and password.
* 2.1.4. System shall allow registered users to reset their password with registered e-mail in case of forgetting.
* 2.1.5. Authenticated users shall be able to sign out of the system

### 2.2. Content Management
#### Content Create
* 2.2.1. All registered users shall be able to build new communities.
* 2.2.2. Community builders shall determine the **community name**, **community description** and **community semantic tag** when they created a new community.
* 2.2.3. A primitive post structure shall be defined for communities by default unless post structure has been defined by community builders. Primitive post structure shall include the data fields of **post title**, **post description** and **post semantic tag**. 
* 2.2.4. Community builders shall be able define new post structure by adding new data fields to primitive post structure.
* 2.2.5. Primitive post structure shall not be deleted.
* 2.2.5. Post data fields shall be able to store **URL, image, video, audio, text, number, date/time, geolocation, PDF, e-mail ** if required
* 2.2.6. Community builders shall be able to decide **whether a label required or not** if required.
* 2.2.7. All registered users shall be able to subscribe a community.
* 2.2.8. All registered users shall be able to create new post structures for the communities that he/she has subscribed 
2.2.9. All registered users shall be able to post to the communities that he/she has subscribed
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

