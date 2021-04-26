### 1. Purpose
Scientific documents that are prepared by many authors across the world have a variety of definitions and have different aspects for specific topics. To conduct qualified research, it is always better to view most of the aspects and research. [PubMed](https://pubmed.ncbi.nlm.nih.gov/) is a well-known medical database that enables users to reach all the medical documents from authors with distinct backgrounds and specialties. That is great for someone to capture a deeper knowledge of a specific medical topic.
### 2. The Scope of the Project
This Project mainly aims to extract scientific documents from Medical Domain and reach domain-specific concepts like anatomy, disease, and patients. 
### 3. Glossary of Terms
| No | <div align="left" > Glossary | 
| --- | --- |
| `User` | The person who uses the system. He/she has a personal valid account. |
| `Admin` | The person who manages the system, makes decisions for further changes or improvements, and has the authorization to grant user access. |
|`Database` |It is where the flow of information is stored.|
| `User`         | The person who uses the system. He/she has a personal valid account. |
| `Admin`        | The person who manages the system, makes decisions for further changes or improvements, and has the authorization to grant user access. |
|`Database`        |It is where the flow of information is stored.|
|`PubMed Database` | PubMed is a medical database to reach medical documents. |
|` Entrez Utilities` | It is a utility that allows users to enter all databases such as PubMed. |

### 4. Intended Users
Doctors, medical staff, medical researchers, admin.
### 5. References
* [PubMed](https://pubmed.ncbi.nlm.nih.gov/)
* [Entrez](https://www.ncbi.nlm.nih.gov/)
* [Wikidata](https://www.wikidata.org/wiki/Wikidata:Main_Page)
### 6. Questionaries
In the early stages of requirements elicitation, questionaries are important to uncover most of the requirements to avoid ambiguity and misunderstandings. It consists of open and closed questions. The terms, concepts, and boundaries of the domain should be well constructed and understood by the designer and all parties involved. Redundant, conflicting, repeating questions should be avoided. Questions should be well-organized, structured, detail-oriented so that there will be no missing parts.
Here is the link for the [Questionnaires](https://github.com/selinkocakusak/swe573/wiki/Requirements-Elicitation-Questionnaires).
### 7. Requirements 
### Functional Requirements
| No | <div align="left" > User Requirements |  |
| --- | --- |--- |
| `1` | User shall be able to create an account by filling in username, email address, and password fields. |Login & Sign-up |
| `2` | User shall be able to make a basic search.|Searching|
| `3` |User shall be able to make an advanced search if the login is successful.| Searching|
| `4` |User shall be able to search by filtering title, abstract, authors, and keywords if the login is successful.|Searching|
| `5` |User shall be able to search multi-word keywords without separating the keywords if the login is successful.| Searching|
| `6` |User shall be able to tag documents from [PubMed](https://pubmed.ncbi.nlm.nih.gov/) if the login is successful.|Tagging|
| `7` |User shall be able to create semantic tags if the login is successful.|Tagging|
| `8` |User shall have a view panel for activities in accordance with preferences if the login is successful.|Activity|

| No | <div align="left" > System Requirements |  |
| --- | --- |--- |
|`1.` |    System shall check if registration fields are filled. |Login & Sign-up |
| |  `1.1.`  System shall throw an exception message if the username is already taken. |Login & Sign-up |
| |  `1.2.`  System shall throw an exception message if the same email address exists. |Login & Sign-up |
| |  `1.3.`  System shall throw an exception message if the email address is not valid. |Login & Sign-up |
| |  `1.4.`  System shall throw an exception message if the password does not match with the password criteria. |Login & Sign-up |
| `2` | System shall grant access to users with the approval of admin.|Login & Sign-up |
| |  `2.1.`  System shall notify admin via mail for sign-up requests. |Login & Sign-up |
| |  `2.2.`  System shall show sign-up requests in the activity panel of admin's view. |Login & Sign-up |
| `3` |System shall record registration information of the user to the database.|Login & Sign-up |
| `4` |System shall enable users to search by filtering title, abstract, authors, and keywords.|Searching|
| `5` |System shall notify if the search topic is not available.|Searching|
| `6` |System shall enable users to search multi-word keywords without separating the keywords (E.g.Separation Anxiety Disorder)|Searching|	
| |  `6.1.` System shall differentiate multi-word terms with merged solo terms.|Searching|
| `7` |Sytem shall inform of new activities through the W3C Activity Stream 2.0.|Activity|
| `8` |System shall enable users to tag documents from [PubMed](https://pubmed.ncbi.nlm.nih.gov/).|Tagging|
| `9` |System shall allow users to create semantic tags.|Tagging|
| |  `9.1.` System shall allow semantic tags associated with the URL from [Wikidata](https://www.wikidata.org/wiki/Wikidata:Main_Page).|Tagging|
| `10` |System shall allow tags only with the proof of concept such as title, abstract, authors, and keywords retrieved from PubMed.|Tagging|
| `11`|System shall gather article information with the help of the [Entrez utilities](https://www.ncbi.nlm.nih.gov/books/NBK25501/).|Tagging|

### Non-functional Requirements
|  | <div align="left" > Availability and Reliability Requirements | 
| --- | --- |
| ``1`` | System shall be up and running 24/7.|
| ``2`` | Software updates shall be applied not more than once a month.|
| |  `2.1.`System shall show a message and length of time for the updates.|
| ``3`` | System shall be in English.|
| ``4`` | System shall have a defect rate less than 2%.|

|  | <div align="left" > Portability Requirements | 
| --- | --- |
| ``1`` | System shall be available in Web Browser.|

|  | <div align="left" > Performance Requirements | 
| --- | --- |
| ``1`` | System shall retrieve documents up to and equal to 5 seconds.|
| ``2`` | System shall allow users to tag up to and equal to 5 seconds.|

|  | <div align="left" > Confidentiality Requirements | 
| --- | --- |
| ``1`` | System shall not share user data with 3rd parties.|

|  | <div align="left" > Usability Requirements | 
| --- | --- |
| `1` | System shall provide the option to tag documents.|
| `2` | System shall provide the latest activities of users.|
| `3` | System shall send tag notifications to users upon their searches.|