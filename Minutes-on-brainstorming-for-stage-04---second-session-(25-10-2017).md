## Minutes on brainstorming for stage 04 - second session (25/10/2017): Kristrún and David over skype

* Initial discussion
  * Possible publication of a technical paper on the basis of this tool. This is still on discussing more in-depth, but some ideas to keep in mind:
     * Role of FLOSS and open research to create tools that enable to "create bridges" between researchers from very different epistemological perspectives
     * Not only specific, but general principles and features which could be useful for similar processes (beyond deconstruction of "innovation")
  * Kristrún explains the final meeting of Candid will be sometime in the 22-26 of January in Amsterdam. David very happy to attend unless new job does not allow him

* Changes towards the final version of the tool
  * Brainstorming (https://awwapp.com/b/uavfh9ixj/) to refresh previous architecture and new changes:
![](https://user-images.githubusercontent.com/1962473/32000454-0ed6674c-b997-11e7-92b5-b1c2690579ae.png)

  * In sum, two main stages left:
    * One consisting on the new architecture and visualisation (more details below), having relationships as content types (stage 04)
    * One extending the visualisation with filtering tools (stage 05). Filtering by at least the thematic areas of the excerpts and the relationships. David suggests, however, to have another requirements session for this after finishing stage 04

### Final requirements for  stage 04

* Finally, neither architecture B or C (from https://user-images.githubusercontent.com/1962473/31897855-db56be7e-b817-11e7-83a5-10bad37c33d3.jpg). Relationships (from this point discursive elements) will be completely dynamic, making the platform more extensible. However, this implies the creation of a set of taxonomies for future filtering in the visualisation. More specifically, regarding changes:
  * Concepts will be renamed to "Excerpts".
     * Relationships will disappear from here, including subsequent changes in the API
     * Thematic Areas (for epinet) will be terms, which are also dynamic. Current terms are: ontological status (of smart);  interdisciplinarity;  inclusion/exclusion (political economy). This will be a taxonomy to be employed in the future filtering. They will not require extra fields (no need to conceptualise them as CTs).
     * The rest of the fields (documents, text, etc.) remain as they are
  * A new content type "Discursive elements" will be created. This will include the following fields:
     * References 0..N to excerpts
     * Text/body
     * Thematic area. This is a different taxonomy for a thematic area related specifically to the discursive relationships. As in the case of the thematic areas for excerpts, they are also dynamics. Current terms which can currently be included are: claim-making, accountability, positioning. This will be another taxonomy to be employed in the future filtering. They will not require extra fields (no need to conceptualise them as CTs).
 
* These changes in the architecture require a complete change in the API. New views will be generated for the excerpts (previous one incorporate relationships and they are not really re-usable) and discursive elements. Additionally, expose also in the API the different thematic areas.
* Create a new visualisation making use of the new API. The version for stage 04 should include the new version of the excerpts, and the discursive elements, presenting the relationships stored in them. Information about them will be visible under a JS event. In sum, all elements except the filtering (left for stage 05)



