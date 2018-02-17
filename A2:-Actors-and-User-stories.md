# A2: Actors and User stories
 
## 1. Actors

![screenshot from 2018-02-06 16-22-01](https://user-images.githubusercontent.com/11355793/35870625-0470367e-0b5a-11e8-96b7-9625f8a23d5b.png)

| Identifier | Description | Examples |
| --- | --- | --- |
| User | Generic user. Has access to public information, such as events and their comments. |  n/a |
| Unregistered | Unauthenticated user. Can register itself or authenticate in the system. | n/a |
| Signed in user | This user is already authenticated and can create their events. | n/a |
| Invited user | This user is invited to event and can invite other users for that event. | n/a |
| Owner | Signed in user who owns their events and can edit event details. | jlopes |
| Administrator | Authenticated user. Responsible for the management of users and for some specific supervisory and moderation functions. | admin |
| API | External APIs that can be used to register or authenticate into the system | Google |
 
## 2. User Stories
 
> User stories organized by actor.
> For each actor, a table containing a line for each user story, and for each user story: an identifier, a name, a priority, and a description (following the recommended structure).
 
### 2.1. User

| Identifier | Name | Priority | Description |	
| --- | --- | --- | --- |
| US01 | Home page | high | As an _User_, I want to access the home page in order to obtain a general idea what can i do on the website. |
| US02 | About page | high | As an _User_, I want to access the about page in order to obtain a detailed idea about the purpose of the website. |
| US03 | Register | high | As an _User_, I want to register myself into the system in order to be able to authenticate myself into the system and to be able to use more funcionalities. |
| US04 | Sign in | high | As an _User_, if I am already registered in the system, I want to sign in myself into the system in order to be able to use more funcionalities. |
 
### 2.2. Unregistered

| Identifier | Name | Priority | Description |	
| --- | --- | --- | --- |
| US05 | Register | high | As an _User_, I want to register myself into the system in order to be able to authenticate myself into the system and to be able to use more funcionalities. |
| US04 | Search | high | As an _Unregistered_, I want to consult public information in order to have access to events and their comments. |
| US05 | Profile | high | As an _Unregistered_, I want to consult my profile information in order to change it as I see fit. |

### 2.3. Registered user

| Identifier | Name | Priority | Description |	
| --- | --- | --- | --- |
| USxx | Create event | high | As a _Signed in user_, I want to create an event in order to make it available. |
| USxx | Accept invite | high | As a _Signed in user_, I want to accept an invite to an event in order to say I intend to attend the event. |
| USxx | Reject invite | high | As a _Signed in user_, I want to reject an invite to an event in order to say I don't intend to attend the event. |

### 2.4. Invited user

| Identifier | Name | Priority | Description |	
| --- | --- | --- | --- |
| USxx | Invite user | high | As an _Invited user_, I want to invite another user in order to allow him to attend the event. |
| USxx | Create thread | high | As an _Invited user_, I want to create a thread in an event in order to introduce a topic of discussion. |
| USxx | Comment thread | high | As an _Invited user_, I want to comment a thread in the event in order to voice my opinion. |
| USxx | Share image | high | As an _Invited user_, I want to share an image in the event in order to  allow other invited users to see it. |
| USxx | Share file | high | As an _Invited user_, I want to share a file in the event in order to  allow other invited users to access it. |
| USxx | Create poll | high | As an _Invited user_, I want to create a poll in the event in order to get the invited users' opinion in a simplified approach. |

### 2.5. Owner

| Identifier | Name | Priority | Description |	
| --- | --- | --- | --- |
| USxx | Event details | high | As an _Owner_, I want to change the event details in order to make event's information accurate. |
| USxx | Remove user | high | As an _Owner_, I want to remove an unwanted user from the event in order to revoke the unwated user's event invitation. |
| USxx | Remove content | high | As an _Owner_, I want to remove unwanted content in the event in order to regulate the event. |

### 2.6. Administrator

| Identifier | Name | Priority | Description |	
| --- | --- | --- | --- |
| USxx | Remove content | high | As an _Administrator_, I want to remove unwanted content in any event in order to regulate the website. |
| USxx | Accept user | high | As an _Administrator_, I want to accept the registration of an user in order to make it able for him to access privileged information. |
| USxx | Ban user | high | As an _Administrator_, I want to remove the access to privileged information for an user in order to remove an unwanted or inactive user. |

 
## A1. Annex: Supplementary requirements
 
> Annex including business rules, technical requirements, and restrictions.
> For each subsection, a table containing identifiers, names, and descriptions for each requirement.
 
## A1. Annex: Supplementary requirements
 
> Annex including business rules, technical requirements, and restrictions.
> For each subsection, a table containing identifiers, names, and descriptions for each requirement.
 
### A1.1. Business rules

|Identifier |	Name |	Description
|BR01 |	Ownership |	Only a user from the same site that the creator of the item (Owner) can lend or register your return
|BR02 |	Return Date "	The return date must be greater than the loan date for one item that has not yet been returned 

### A1.2. Technical requirements
 
| Identifier | Name | Description |	
| --- | --- | --- | --- |
| TR01 | Availability |  The system must be available 99 percent of the time in each 24-hour period. |
| TR02 | Accessibility |  The system must ensure that everyone can access the pages, regardless of whether they have any handicap or not, or the Web browser they use. |
| TR03 | Usability |  The system should be simple and easy to use. |
| TR04 | Performance | The system should be fast enough to ensure the user's attention. |
| TR05 | Web Application |  The system should be implemented as a Web application with dynamic pages (HTML5, JavaScript, CSS3 and PHP). |
| TR06 | Portability |  The server-side system should work across multiple platforms (Linux, Mac OS, etc.). |
| TR07 | Database |  The PostgreSQL 9.4 database management system must be used. |
| TR08 | Security |  The system shall protect information from unauthorised access through the use of an authentication and verification system. |
| TR09 | Robustness | The system must be prepared to handle and continue operating when runtime errors occur. |
| TR10 | Robustness | The system must be prepared to handle and continue operating when runtime errors occur. |
| TR11 | Robustness | The system must be prepared to handle and continue operating when runtime errors occur. |
| TR12 | Scalability | The system must be prepared to deal with the growth in the number of users and their actions. |
| TR13 | Ethics | The system must respect the ethical principles in software development (for example, the password must be stored encrypted to ensure that only the owner knows it). |

### A1.3. Restrictions

| Identifier | Name | Description |	
| --- | --- | --- | --- |
| C01 | Deadline |  The system should be ready on 28. 05. 2018 for the final presentation and discussion. |