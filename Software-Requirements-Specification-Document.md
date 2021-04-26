### Requirements 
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


