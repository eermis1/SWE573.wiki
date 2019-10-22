# SWE 573 / Project Requirements Document
***
## 1. About CommunityC Project
***
The aim of the project is to build a web platform that allows to people to share their experiences, wishes and requests, hobbies or campaigns and its related documents such as videos, musics or photos. 

## 2. Functional Requirements
***
### 2.1. Sign In & Login / Logout Process
1. Unregistered users shall be able to sign up with their name, surname, e-mail address, username, age and gender.
2. System shall be able to reject username & e-mail that are already in use in order to prevent duplicate users
3. System shall allow registered users to login with either e-mail and password or username and password.
4. System shall allow registered users to reset their password with registered e-mail in case of forgetting.
5. Authenticated users shall be able to sign out of the system

### 3.2. Content Management
#### 3.2.1 Content Creation
1. All registered users shall be able to build new communities.
2. Community builders shall determine the **community name**, **community description** and **community semantic tag** when they created a new community.
3. A primitive post structure shall be defined for communities by default unless post structure has defined by community builders. Primitive post structure shall include **post title**, **post description** and **post semantic tag**. 
4. Community builders shall be able define new post structure by adding new labels to primitive post structure.
5. Primitive post structure shall not be deleted.
5. Post labels shall store **URL, image, video, audio, text, number, date/time, geolocation, PDF, hyperlink** if required
6. Community builders shall be able to decide whether **a label required or not** if required.
8. Any registered user shall be able to create new post structure for any community.
9. Any registered user shall be able to post to any community under community post structure
#### 3.2.2 Content Edit
1. Community name, description and semantic tag **shall be edited by only its community builder**.
2. A post structure shall be edited by only its builder.
3. A post content shall be edited by only its builder.
#### 3.2.3 Content Deletion
1. A community can be deleted by only its builder.
2. A post can be deleted by only its builder.
#### 3.2.4 Semantic Tag
1. Semantic tag shall be connected to Wikidata. All registered users shall be able to fill the semantic tag label freely and related Wikidata results shall be shown to users. Users should be able to select either Wikidata suggestion or continue with typed one. Either way, related results shall be kept in the database. 

### 3.3. Homepage
#### 3.3.1. Displaying Most Populars
1. All registered users & public should be able to see Top5 community names on the homepage.
2. All registered users & public should be able to see Top5 community builder usernames on the homepage
3. All registered users & public should be able to see Top5 active usernames on the homepage.
4. All registered users should be able to see last 5 community ,that they have been recently subscribed, on the homepage.
#### 3.3.2. Top Posts
1. All users shall be able to see top posts on the homepage. Top posts shall be defined depending their number of view and number of comment.
#### 3.2.3. Search Bar Functionalities
1. System shall allow all users to search posts, comments or communities by keyword, username, date
2. System shall allow all users to semantic search

### Homepage & Sign In, Login Process Mockups
#### 1. Homepage
![](https://s3.amazonaws.com/assets.mockflow.com/app/wireframepro/company/Ca9c157e4ecdfb5305821c7cd34b9fe78/projects/M5c15d1517f943d0ff3838838a75866771570976399801/pages/D61ea2a0a8b0f227b2aa6aadafce65274/image/D61ea2a0a8b0f227b2aa6aadafce65274.png)
#### 2. Login Page
![](https://s3.amazonaws.com/assets.mockflow.com/app/wireframepro/company/Ca9c157e4ecdfb5305821c7cd34b9fe78/projects/M5c15d1517f943d0ff3838838a75866771570976399801/pages/D0889d6d77bfbab873b27bcc98be94d50/image/D0889d6d77bfbab873b27bcc98be94d50.png)
#### 3. Sign Up Page
![](https://s3.amazonaws.com/assets.mockflow.com/app/wireframepro/company/Ca9c157e4ecdfb5305821c7cd34b9fe78/projects/M5c15d1517f943d0ff3838838a75866771570976399801/pages/D7648e43db251ea0a625d8e5f09e314f9/image/D7648e43db251ea0a625d8e5f09e314f9.png)
![](https://s3.amazonaws.com/assets.mockflow.com/app/wireframepro/company/C11269a2aeb6892287d22863770828be7/projects/M58b7c49cd277268c92e37ff60107f2ca1571001587776/pages/10524a38a77a4f088382d63284603e0f/image/10524a38a77a4f088382d63284603e0f.png)


### 3.4. User Profile (CommunityC Profile)
1. Registered Users shall be able to fill their profile with their hobbies, job, university, twitter or facebook account link.
2. Registered Users shall be able to add a profile picture or edit the existing one.
3. Users shall be able to see their comments, posts or communities on their CommunityC profile.

## 4. Non - Functional Requirements
1. System shall comply with KVK
2. System shall prevent pornographic materials in 3 seconds
3. System shall store the user information safely to prevent attacks.
4. 10MB'lik data 3 snde yüklenmeli
5. System shall be portable.

