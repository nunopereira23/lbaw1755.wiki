# A2: Actors and User stories
 
## 1. Actors

![screenshot from 2018-02-17 22-40-49](https://user-images.githubusercontent.com/11355793/36346284-aa98d6e6-1433-11e8-88e9-cbb9ae407bf4.png)

| Identifier | Description | Examples |
| --- | --- | --- |
| User | Generic user. Has access to public information, such as events and their comments. |  n/a |
| Visitor| Unauthenticated user. Can register itself or sign in. | n/a |
| Signed in user | This user is already signed in and can create their events. | n/a |
| Invited user | This user is invited to event and can invite other users for that event. | n/a |
| Owner | Signed in user who owns their events and can edit event details. | jlopes |
| Administrator | Authenticated user. Responsible for the management of users and for some specific supervisory and moderation functions. | admin |
| API | External APIs that can be used to register or authenticate into the system | Google |
 
## 2. User Stories

### 2.1. Visitor

| Identifier | Name | Priority | Description |	
| --- | --- | --- | --- |
| US01 | Register | high | As an _Visitor_, I want to register myself into the system in order to be able to authenticate myself into the system. |
| US02 | Sign in | high | As the _Visitor_, if I am already registered in the system, I want to sign in myself into the system in order to be able to use more funcionalities and access privileged information. |
 
### 2.2. User

| Identifier | Name | Priority | Description |	
| --- | --- | --- | --- |
| US03 | Home page | high | As an _User_, I want to access the home page in order to obtain a general idea what can i do on the website. |
| US04 | About page | high | As an _User_, I want to access the about page in order to obtain a detailed idea about the purpose of the website. |
| US05 | Events page | high | As an _User_, I want to access the events page in order to access all public events. |
| US06 | Search | high | As an _User_, I want to consult public information in order to have access to events and their comments. |

### 2.3. Signed in user

| Identifier | Name | Priority | Description |	
| --- | --- | --- | --- |
| US07 | Create event | high | As a _Signed in user_, I want to create an event in order to make it available. |
| US08 | Invite user | high | As a _Signed in user_, I want to invite other users on my created events. |
| US09 | Profile | high | As an _Signed in user_, I want to consult my profile information in order to change it as I see fit. |
| US10 | Create thread | high | As an _Signed in user_, I want to create a thread in an event in order to introduce a topic of discussion. |
| US11 | Comment thread | high | As an _Signed in user_, I want to comment a thread in the event in order to voice my opinion. |
| US12 | Share image | high | As an _Signed in user_, I want to share an image in the event in order to  allow other invited users to see it. |
| US13 | Share file | high | As an _Signed in user_, I want to share a file in the event in order to  allow other invited users to access it. |
| US14 | Create poll | high | As an _Signed in user_, I want to create a poll in the event in order to get the invited users' opinion in a simplified approach. |

### 2.4. Invited user

| Identifier | Name | Priority | Description |	
| --- | --- | --- | --- |
| US15 | Invite user | high | As an _Invited user_, I want to invite another user in order to allow him to attend the event i was invited to. |
| US16 | React to invitation | high | As a _Invited user_, I want to express my opinion to invitation from other user. |

### 2.5. Owner

| Identifier | Name | Priority | Description |	
| --- | --- | --- | --- |
| US17 | Event details | high | As an _Owner_, I want to change the event details in order to make event's information accurate. |
| US18 | Remove user | high | As an _Owner_, I want to remove an unwanted user from the event in order to revoke the unwated user's event invitation. |
| US19 | Remove content | high | As an _Owner_, I want to remove unwanted content in the event in order to regulate the event. |

### 2.6. Administrator

| Identifier | Name | Priority | Description |	
| --- | --- | --- | --- |
| US20 | Remove content | high | As an _Administrator_, I want to remove unwanted content in any event in order to regulate the website. |
| US21 | Accept user | high | As an _Administrator_, I want to accept the registration of an user in order to make it able for him to access privileged information. |
| US22 | Ban user | high | As an _Administrator_, I want to remove the access to privileged information for an user in order to remove an unwanted or inactive user. |
 
## A1. Annex: Supplementary requirements
 
### A1.1. Business rules

| Identifier |	Name |	Description |
| --- | --- | --- |
| BR01 | Ownership | Only the owner of the event can make changes in the event details. |
| BR02 | Date of event | The date of the event can not be in the past. |

### A1.2. Technical requirements
 
| Identifier | Name | Description |	
| --- | --- | --- |
| TR01 | Availability |  The system must be available 99 percent of the time in each 24-hour period. |
| TR02 | Accessibility |  The system must be accessible on different Web browsers. |
| TR03 | Usability |  The system should be simple and easy to use. |
| TR04 | Performance | The system should be fast enough to ensure the user's attention. |
| TR05 | Web Application |  The system should be implemented as a Web application with dynamic pages (HTML5, JavaScript, CSS3 and PHP). |
| TR06 | Portability |  The server-side system should work across multiple platforms (Linux, Mac OS, etc.). |
| TR07 | Database |  The PostgreSQL 9.4 database management system must be used. |
| TR08 | Security |  The system shall protect information from unauthorised access through the use of an authentication and verification system. |
| TR09 | Robustness | The system must be prepared to handle and continue operating when runtime errors occur. |
| TR10 | Scalability | The system must be prepared to deal with the growth in the number of users and their actions. |
| TR11 | Ethics | The system must respect the ethical principles in software development (for example, the password must be stored encrypted to ensure that only the owner knows it). |

### A1.3. Restrictions

| Identifier | Name | Description |	
| --- | --- | --- |
| C01 | Deadline |  The system should be ready on 28. 05. 2018 for the final presentation and discussion. |