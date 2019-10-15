# SWE 573 / Project Requirements Document
## 1. About CommunityC Project
***
The aim of the project is to build a web platform that allows to people to share their experiences, wishes and requests, hobbies or campaigns and its related documents such as videos, musics or photos.

Other details will be added based on the upcoming lectures.

## 2. User Types of CommunityC
There are three types of user groups have been planned to maintain web platform. 
Key highlights of the user groups are;
## tek bir kullanıcı tipi var isteyen community açar isteyen varolan community'ye post atar. Aşağıdaki mantıkları düzelt

1. Community Builders: The users who are able to create communities and are able to edit the existing ones.
2. Standard Users: The users who are only able to contribute existing communities under community conditions.
3. Public: The users that are only able to see the comments, posts and communities.

Please note that Community Builders and Standard Users are able to post & comment to any community.

## 3. Functional Requirements
***
### 3.1. Sign In & Login Process
1. Unregistered users shall be able to sign up with their name, surname, e-mail address, username, age and their gender.
2. System shall be able to reject username & e-mail that are already in use in order to prevent duplicate users
3. E-mail validation shall be processed by a confirmation mail which has been sen to user's e-mail address. 
4. System shall allow registered users to login with either e-mail and password or username and password.
5. System shall allow registered users to reset their password with registered e-mail in case of forgetting.
6. Authenticated users shall be able to sign out of the system

### 3.2. Content Management
1. Community builders shall be able to create new communities.
2. Community builders shall determine community name, community description and community semantic tag ,which is connected to Wikidata.
3. A primitive post structure shall be defined for communities as a default. In other words, it shall be automatically assigned to communities unless post structure is defined by community builders. Primitive post structure shall include post title, post description and post semantic tag. 
4. Community builders shall be able create new post structures in addition to primitive one. Furthermore, community builders shall be able to add new labels that can store URL, pictures, photos, text, e-mail, geolocation PDF, MSOffice documents.

![](https://s3.amazonaws.com/assets.mockflow.com/app/wireframepro/company/C11269a2aeb6892287d22863770828be7/projects/M58b7c49cd277268c92e37ff60107f2ca1571001587776/pages/10524a38a77a4f088382d63284603e0f/image/10524a38a77a4f088382d63284603e0f.png)

5. Community builders shall be able to decide whether a label required or not.
6. Community Builders shall be able to edit existing post structures of all communities.
7. Community Builders shall be able to create new post structures under any community.
8. Semantic Tag label shall be connected to Wikidata. Community builders or standard users shall be able to fill the label freely and Wikidata suggestions shall be shown to community builders or standard users for selection. Users shall be able to continue with their own label or suggested tag to crate a post.
9. All registered users shall be able to subscribe any community.
10. Standard users shall be able to post to communities if they subscribed.
11. Standard users shall be able to post to communities under community conditions (post structure)
11. System shall allow all registered to comment any post.
12. System shall allow all registered users to edit their own comment, post or community.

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

### Homepage & Sign In, Login Process Mockups
#### 1. Homepage
![](https://s3.amazonaws.com/assets.mockflow.com/app/wireframepro/company/Ca9c157e4ecdfb5305821c7cd34b9fe78/projects/M5c15d1517f943d0ff3838838a75866771570976399801/pages/D61ea2a0a8b0f227b2aa6aadafce65274/image/D61ea2a0a8b0f227b2aa6aadafce65274.png)
#### 2. Login Page
![](https://s3.amazonaws.com/assets.mockflow.com/app/wireframepro/company/Ca9c157e4ecdfb5305821c7cd34b9fe78/projects/M5c15d1517f943d0ff3838838a75866771570976399801/pages/D0889d6d77bfbab873b27bcc98be94d50/image/D0889d6d77bfbab873b27bcc98be94d50.png)
#### 3. Sign Up Page
![](https://s3.amazonaws.com/assets.mockflow.com/app/wireframepro/company/Ca9c157e4ecdfb5305821c7cd34b9fe78/projects/M5c15d1517f943d0ff3838838a75866771570976399801/pages/D7648e43db251ea0a625d8e5f09e314f9/image/D7648e43db251ea0a625d8e5f09e314f9.png)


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

