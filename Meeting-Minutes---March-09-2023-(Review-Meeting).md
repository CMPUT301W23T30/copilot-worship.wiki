**Meeting Minutes - March 9 2023**

***
**ATTENDANCE**

***
- [x] Sean M
- [x] Xinheng Xie
- [ ] Christine
- [x] Bohan
- [x] Shuli
- [x] Maarij
***


**TAKEAWAYS**
* We don't need to NOT geolocation search for the map
* Sprint planning should have lists of stuff we plan to be done, so we can keep a good pace of development and good planning
* Make sure to have review meeting
* Good job merging!
* Will do informal demos, and all members should speak about the stuff ya did
* Demo might replace standup, but probably not
* Confirm sthings like geo, object and whether to store before adding qr to db
* Relocate and follow should be one button
* Maybe try atleast truncating the co-ords
* Qr gallery Things are too small
* Add labels to gallery to describe what the values mean
* Stretch goal, navigate to qr codes on the map. If you have scanned qr code, display all info.
* Consistency in back button. Should be the same everywhere
* Its probably okay to not have a back button but keep in track ease of use and intuitiveness
* Consistent colouring
* Consider variables for colours, to make changing easier
* Good pace! So we can go above and beyond for more points


# Standup
***
### Maarij
* Done
   * QR code is hashed and scored
   * Naming is almost done
* Will do
   * Visual representation
   * Unique name
   * Leaderboard db
* Troubles
   * Trouble with Gradle
***

### Sean
* Done
   * Finished two user stories (Phone authentication and seeing players that have scanned the same QR code (rlly rough)
   * Extended some Db Functionality
* Will do
   * UML, Testing and documentation
* Troubles
   * Mocking Db for tests not working
   * Cant click on item in list when list contains clickable item. Needs to keep working on that

***

### Shuli
* Done
   * Google map implemented
   * Added functions for the google maps, button to follow player and button to locate player
 
* Will do
   * Clarify about what we need to do about searching about QR codes
   * Will finish parts related to map

* Troubles
   * Google map API needs money
   * Emulator doesn't work with map properly

***

### Bohan
* Done
   * Taking photos of QR Codes
 
* Will do
   * Keep fixing the bugs
   * Find a way to store low quality images and pass them to the db
* Troubles
   * Solve bugs from writing code into main activity


***
### Xinheng Xie
* Done
   * Fix Gallery and Adapter for Player QR Codes
   * Made Search Players activity and Player gallery for those
 
* Will do
   * Change gallery to recycle view 
   * QR Gallery just shows all QR codes, but we need it to query for qr codes for specific player
   * In search player will show other players profiles

* Troubles
   * Had to learn how to do Recycler view

