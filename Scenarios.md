## **Project Scenarios**



**SCENARIO 1**<br> Searching documents from PubMed. <br><br> 
**ACTORS:** <br>User, System, PubMed Database (through Entrez utilities)<br> 
**<br>PRECONDITIONS:** <br>Sign up is needed. For signing up, admin needs to approve. Log in is also required for the advanced search section.
<br> **<br>ROLES:**
<br> Onur logs into the system. 
<br> Onur clicks "Advanced Search" field on the right side of the main page.
<br> Onur clicks on the “All Fields” dropbox menu and selects one of the items. <br> Then Onur enters a value in the search box and clicks add button.<br>  According to all items added, system creates a machine-readable query, and connects to PubMed. Then, system gives the search topic results in a list. <br> Onur observes the list and clicks one of the articles for his preference. <br> System gets the selection and displays the document <br>The displayed article is provided with title, abstract, authors, and keywords retrieved from PubMed with Entrez utilities' help.<br> 
**<br>WHAT MIGHT GO WRONG:** 
<br>The value entered by Onur can exceed maximum length criteria of the search label. System then shall throw an exception related to text length criteria.
<br> The topic entered by Onur is not available in PubMed. Then the application shall inform Onur about the unavailability of the topic.<br> 
**<br> OTHER ACTIVITIES:**
Onur uses search engine in a correct way. But the system cannot retrieve data from PubMed. Admin shall be informed about it.
<br> 
**<br> SYSTEM STATE ON COMPLETION:**
Query box lists each selection of user and creates a machine language. System gets the exact topic that Onur entered. System scans the value in PubMed. System shows all the information gathered together related to the topic. The articles found will be shown to Onur line by line. The total number of articles found also will be shown to Onur.
<br>

 [Mock up](https://github.com/selinkocakusak/swe573/wiki/Mock-ups)
***

**SCENARIO 2** <br>Tagging documents to Application and activity stream<br>

**ACTORS:** <br>User, System, Database

**PRECONDITIONS:** <br>Sign up is needed. For signing up, admin needs to approve. Log in is also required for tagging documents.

**ROLES:** 
<br>User selects “Tag Docs” tab in the left side of the screen. <br>User tags scientific documents from PubMed.<br> User tags document manually and for non-existing documents, user can tag new documents by “Insert Doc” button.<br> User generates semantic tags associated with URL from Wikidata, for this link field should be filled.<br> User can specify documents by adding abstract, authors, and keywords retrieved from PubMed. Retrieving and connecting to database are through Entrez utilities. <br>After the completion of fields, user can click “submit button”. <br>User is  also informed of new activity in accordance with interest through The W3C Activity Stream. 

**WHAT MIGHT GO WRONG:** 
<br>User might tag irrelevant for a topic. Then other users have ability to report that kind of tags. The application shall alert admin for these tags.
<br>A content tagged from Wikidata might be deleted. Then users can report that. The application shall alert admin for unavailability of Wikidata tag.

**SYSTEM STATE ON COMPLETION:**
<br>System records tags to database. System connects to PubMed database for the tags though Entrez utilities. W3C Activity Stream is active for new tags.
<br>

 [Mock up](https://github.com/selinkocakusak/swe573/wiki/Mock-ups)