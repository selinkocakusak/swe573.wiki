### Requirements Elicitation Document

Scientific documents that are prepared by many authors across the world have a variety of definitions and have different aspects for specific topics. To conduct qualified research, it is always better to view most of the aspects and research. [PubMed](https://pubmed.ncbi.nlm.nih.gov/) is a well-known medical database that enables users to reach all the medical documents from authors with distinct backgrounds and specialties. That is great for someone to capture a deeper knowledge of a specific medical topic.

### The Scope of the Project

This Project mainly aims to extract scientific documents from Medical Domain and reach domain-specific concepts like anatomy, disease, and patients. The requirements for this project as follows:
| No |     Requirements | 
| --- | --- |
| `1` | User shall be able to create an account by filling in username, email address, and password fields. |
| |  `1.1.`  System shall throw an exception message if the username is already taken. |
| |  `1.2.`  System shall throw an exception message if the same email address exists. |
| |  `1.3.`  System shall throw an exception message if the email address is not valid. |
| |  `1.4.`  System shall throw an exception message if the password does not match with the password critearia. |
| `2` | User shall be granted access with the approval of admin.|
| |  `2.1.`  System shall notify admin via mail for sign-up requests. |
| |  `2.2.`  System shall show sign-up requests in the activity panel of admin's view. |
| `3` |System shall record registration information of the user to the database.|
| `4` |System shall enable users to make a basic search.|
| `5` |System shall enable users to make an advanced search.|
| `6` |System shall enable users to search multi-word keywords without separating the keywords (E.g.Polycystic ovary syndrome)|	
| |  `6.1.` System shall differentiate multi-word terms with merged solo terms.|
| `7` |User shall be informed of new activities through the W3C Activity Stream 2.0.|
| `8` |System shall enable users to tag documents from [PubMed](https://pubmed.ncbi.nlm.nih.gov/).|
| `9` |User shall be able to create semantic tags.|
| |  `9.1.` System shall allow semantic tags associated with URL from [Wikidata](https://www.wikidata.org/wiki/Wikidata:Main_Page).|
| `10` |System shall allow tags only if the proof of concept such as title, abstract, authors, and keywords retrieved from PubMed.|
| `11`|System shall gather article information with the help of the [Entrez utilities](https://www.ncbi.nlm.nih.gov/books/NBK25501/).|
	

### Questionaries

In the early stages of requirements elicitation, questionaries are important to uncover most of the requirements to avoid ambiguity and misunderstandings. It consists of open and closed questions. The terms, concepts, and boundaries of the domain should be well constructed and understood by the designer and all parties involved. Redundant, conflicting, repeating questions should be avoided. Questions should be well-organized, structured, detail-oriented so that there will be no missing parts.

Here is the link for the [Questionnaires](https://github.com/selinkocakusak/swe573/wiki/Requirements-Elicitation-Questionnaires).
