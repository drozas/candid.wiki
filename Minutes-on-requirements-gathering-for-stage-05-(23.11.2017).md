David's notes beforehand:

  * Requirements for final stage (05)
     * Filters for discursive relationships and excerpts
     * Effects? (e.g. play with opacity, size, etc.)
     * UI: Buttons, tooltip like?
  *  Domain and hosting (before closing budget). Final deployment
  * Time allocation (after viva). Deadline
  * Amsterdam. Presentation?


ARCHITECTURAL CHANGES

* Changing menus names: thematic areaas become discursive chart, and credits becomes about the project (no change urls!) (C+E)
* Change CTs labels: excerpts become concepts and discursive relationships become TODO (no urls!) (E)
* Same for these labels on dataviz (E)

LAYOUT CHANGES

* Key label goes (C+E)
* Info table to the right and it disappears after mouseout (check JS) (C+E)
* Height of the SVG  * 2 (C+E)
* Circles font size and r (C+E)
* Links of the OldDisrcusiveRels are remove (E)
* We modify the template of each of the vocabularies in order to remove the subscribe to (C+E)

FILTERING

* There will be filters only for discursive relationships thematic areas
* We create buttons via JS with the total of thematic areas
* When click, hide all of the discursive rels nodes, which have become orphan after deleting that specific thematic area
* Then, run another check in which we check all of the nodes, which are now orphan after deleting the relatioinship between the discursive node and the concept node
* Then, run another filtering check in which we delete all of the concepts which do not have a relationship with any discursive node