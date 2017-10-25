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
    * One consisting on the new architecture and visualisation, having relationships as content types (stage 04)
    * One extending the visualisation with filtering tools (stage 05)


* Kristrún provides an overview of the current status of the platform and the main areas to work on after the discussions in Bergen.
* Three main areas were identified:
  * 1#. Discursive relationships. Two different models for the architecture are discussed. We concluded model A (see picture attached below) is more powerful, since it allows to store different properties for the instances of the different relationships. This will comprise a new stage (04) consisting on:
      * Create content types for each of the discursive relationships for the epinet site (Kristrún will forward these to David).
      * Each instance of the discursive relationship will have:
          * A title (mandatory, just for admin purposes)
          * A description (basic text, as in the case of the short description for current implementation of metaconcepts).
   
          * Future fields could be added (e.g. weight as an integer), but Kristrún suggests this could be do in a different stage. Keep in mind the platform should be flexible in this sense, though.
      * Kristrún explains for the CANDID case these relationships should be dynamic (researchers could create as many types of relationships as they need). David suggests to revisit this feature after having stage 04, but it will be kept in mind for the design of the architecture.
  * 2#. Adding filters for the visualisation. We identify at least Thematic Areas and Type of Discursive relationship (as with model A in #1). The requirements will be collected once stage 04 is done, since this has a strong dependency on the architecture.
  * 3#. Adding a temporal dimension.
    * Kristrún mentions a possible new functionality that emerged from the discussion in Bergen: represent the changes negotiated in the different concepts along time. For example, certain pieces of the description of the object were discussed during specific periods of the project. 
    * David suggests this might be better represented as part of a different visualisation. In any case, David advices different revisions should be kept, as it is right now, so then we could visually track the differences between these different revisions (diff-like). Certain revisions could be tagged with the period of the negotiation of the specific concept.
    * Another approach, after brainstorming about the architectural model A, would consist of including this as a filter. This would also require to include a "Type of phase" as part of the different instances of discursive relationships created by the researchers. For example, we could create an instance of a mediation relationship with a specific description, selecting a phase. Then, a different one, with the new description and a different stage. The visualisation then could include more filters regarding these: "visualise only those concepts and their semantic relationships which occurred during phase X". 
    * David suggests we should do this in a different iteration (after 04 and 05 are done), since we may come up with better ideas after seen the tool then.
* Timing
  * David and Kristrún agree that David will start the development of the next stage after submitting his PhD (est. middle of September).



