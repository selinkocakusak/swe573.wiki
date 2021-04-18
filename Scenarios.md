## **Project Scenarios**



**SCENARIO 1 - Searching documents from PubMed**<br>
**ACTORS:** <br>User, System, PubMed Database (through Entrez utilities) 
 **<br>ROLES:**
<br> Onur is a doctor who wants to make searches from PubMed. He needs to make an advanced search about Dementias.
**<br>PRECONDITIONS:** <br>Sign up is needed. For signing up, the admin needs to approve. Log in is also required for the advanced search section.
<br> **<br>ACTIONS:** <br>
* Onur logs into the system. 
* He clicks the "Advanced Search" field on the left side of the main page.
* He clicks on the “All Fields” dropbox menu and selects the "title" label. 
* Then Onur enters "Peripheral artery disease" in the search box and clicks the "Add" button.
* According to the item added, the Query box creates a machine-readable query.
* He clicks on the "Search" button.
* The system connects to the PubMed database. Then, the system gives the search topic results in a list. <br> He clicks the total number under the "Results" label for the exact topic.
* The system redirects to the list of 2,722 results. He observes them and clicks one of the articles for his preference. 
* System gets the selection and displays the document. The displayed article is provided with title, abstract, authors, and keywords retrieved from PubMed with Entrez utilities' help.<br> 

**<br>WHAT MIGHT GO WRONG:**
<br>The value entered by Onur can exceed the maximum length criteria of the search label. The system then shall throw an exception related to text length criteria.
<br> The topic entered by Onur is not available in PubMed. Then the application shall inform Onur about the unavailability of the topic. 
**<br> OTHER ACTIVITIES:**
<br> Onur uses search engine in a correct way. But the system cannot retrieve data from PubMed. The system shall inform Admin about it.
<br> 
**SYSTEM STATE ON COMPLETION:**
<br> Query box lists each selection of user and creates a machine-readable query. The system gets the exact topic that Onur entered. System scans the topic in PubMed. The system shows all the information gathered together related to the topic. The articles found will be shown to Onur line by line. The total number of articles found will also be shown to Onur.
<br>

 [Mock up](https://github.com/selinkocakusak/swe573/wiki/Mock-ups)
***

**SCENARIO 2 - Tagging documents to Application**<br>

**ACTORS:** <br>User, System, Database
**<br>ROLES:**
<br> Ali is a cardiologist who wants to try tagging articles from PubMed. His tag is about atherosclerosis.<br>
**PRECONDITIONS:** <br> Logging in with a valid email/username and password is required for tagging documents. 
<br>
**ACTIONS:** 
* Ali searches for the topic "Coronary artery disease".
* The search results retrieved from PubMed are listed for him.
* System redirects him to the selected document.
* He chooses "atherosclerosis" from the document keywords.
* He realizes he needs to tag a document for "atherosclerosis".
* He fills in the link box with Wikidata URL for "atherosclerosis".
* He clicks the "Add Tag" field.
* System records added tag. 

**WHAT MIGHT GO WRONG:** 
<br>User might tag irrelevant items for a topic. Then other users have the ability to report that kind of a tag. The application shall alert the admin for these tags.
<br>A content tagged from Wikidata might be deleted. Then the user can report that. The application shall alert the admin and the user who tagged for unavailability of the Wikidata tag.<br>
**SYSTEM STATE ON COMPLETION:**
<br>System connects to PubMed database for the tags through Entrez utilities. The system records tags to the database. 
<br>

 [Mock up](https://github.com/selinkocakusak/swe573/wiki/Mock-ups)
***

**SCENARIO 3 - Viewing Personal Activities**<br>

**ACTORS:** <br>User, System, Database
**<br>ROLES:**
<br> Ali is a cardiologist who wants to see what he has searched and tagged before. <br>
**PRECONDITIONS:** <br> Logging in with a valid email/username and password is required for activity viewing. 
<br>
**ACTIONS:** 
* Ali selects the "Recent Activities" field from the left side of the main page. 
* The system gives a list for activities of personal and activities of others.
* He clicks on his latest tag for "atherosclerosis".
* He checks if the tag is valid.
* He goes back to the list of activities.
* He clicks the last query he had made for "Coronary artery disease".
* The system gives the search topic results in a list. <br> He observes the list and clicks one of the articles for his preference.
* THe system gets the selection and displays the document. The displayed article is provided with title, abstract, authors, and keywords retrieved from PubMed with Entrez utilities' help.<br> 

**<br>WHAT MIGHT GO WRONG:**
<br> The tag that Ali created earlier is not available in Wikipedia. Then the system shall throw an exception error for the unavailability of the topic. <br>
**SYSTEM STATE ON COMPLETION:**
<br> Activity box lists each of the activities of personal and activities of others. After the selection of Ali, the system redirects to the tag or to the document. 
<br>

 [Mock up](https://github.com/selinkocakusak/swe573/wiki/Mock-ups)