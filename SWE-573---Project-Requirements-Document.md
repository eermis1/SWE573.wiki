# SWE 573 / Project Requirements Document
## About CommunityC Project
***
The aim of the project is to build a web platform that allows to people to share their experiences, wishes, hobbies or campaigns and its related documents such as videos, musics or photos.

## User Types of CommunityC
***
TBD

## Functional Requirements
***
### 1. Sign In & Login Process
| Req. No | Functional Requirement | Available For |
|---------| ---------------------- | ------------- |
| 1.1 | Users shall be able to sign up with their name, surname, e-mail adress, username, telephone number, age and their gender. | Public |
| 1.2 | Authentication shall be processed by e-mail / verification code or telephone number / verification code process depending on user's selection. | Public |
| 1.3 | System shall allow people to login with either e-mail or username and their passwords.| Community Builder, Standart User|
| 1.4 | System shall allow users to reset their password with registed e-mail in case of forgetting| Community Builder, Standart User|
| 1.5 | Users shall be able to fill their profile with their hobbies, job, university, twitter or facebok account and profil picture | Community Builder, Standart User |
| 1.6 | Authenticated user shall be able to sign out of the system.| Community Builder, Standart User |

### 2. Displaying Most Popular Posts, Communities & Ussers 

| Req. No | Functional Requirement | Available For |
|---------| ---------------------- | ------------- |
|2.1| Users should be able to see top5 post on the homepage| Community Builder, Standart User, Public |
|2.2| Users should be able to see top5 communities on the homepage| Community Builder, Standart User, Public |
|2.3| Users should be able to see top5 users on the homepage| Community Builder, Standart User, Public |

### 3. Community, Post and Comment Structure 
| Req. No | Functional Requirement | Available For |
|---------| ---------------------- | ------------- |
|3.1| Community Builder should be able to create new communities with any form. | Community Builder |
|3.2| Standart Users shall be able to post to any community| Standart User |
|3.3| Community Builders and Standart Users shall be able to comment to any post | Community Builder, Standart User|
|3.4| A form of any community shall be changed by only Community Builders | Community Builder |
