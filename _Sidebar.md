# Contents
***
&nbsp;1. [Project overview][overview]<br>
  &nbsp;&nbsp;&nbsp;1.1. [High Level System View][highLevelSystemView]<br>
  &nbsp;&nbsp;&nbsp;1.2. [Restrictions on use][restrictionsOnUse]<br>
  &nbsp;&nbsp;&nbsp;1.3. [Other Implementations][otherImplementations]<br>
&nbsp;2. [Mikey Sakke Overview][mikeySakke]<br>
&nbsp;3. [Architecture][architecture]<br>
  &nbsp;&nbsp;&nbsp;3.1. [Design Decisions][designDecisions]<br>
  &nbsp;&nbsp;&nbsp;3.2. [Software Structure][softwareStructure]<br>
&nbsp;4. [Building][building]<br>
  &nbsp;&nbsp;&nbsp;4.1. [Display Options][displayOptions]<br>
&nbsp;5. [Doxygen][doxygen]<br>
&nbsp;6. [APIs][apis]<br>
  &nbsp;&nbsp;&nbsp;6.1. [ECCSI API][eccsiAPI]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.1.1. [ECCSI Sign][eccsiSign]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.1.2. [ECCSI Verify][eccsiVerify]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.1.3. [ECCSI Validate SSK][eccsiValidateSSK]<br>
  &nbsp;&nbsp;&nbsp;6.2. [SAKKE API][sakkeAPI]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.2.1. [SAKKE Create SED][sakkeCreateSED]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.2.2. [SAKKE Extract SSV][sakkeExtractSSV]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.2.3. [SAKKE Validate RSK][sakkeValidateRSK]<br>
  &nbsp;&nbsp;&nbsp;6.3. [MS Database API][msDatabaseAPI]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.3.1. [Community Management][communityManagement]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.3.2. [Community Get Functions][communityGetFunctions]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.3.3. [User Management][userManagement]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.3.3. [User Get Functions][userGetFunctions]<br>
&nbsp;7. [To Do][toDo]<br>
&nbsp;8. [Contact details][contactDetails]<br>

[overview]: https://github.com/jim-b/ECCSI-SAKKE/wiki#1-project-overview
[highLevelSystemView]: https://github.com/jim-b/ECCSI-SAKKE/wiki#11-high-level-system-view
[restrictionsOnUse]: https://github.com/jim-b/ECCSI-SAKKE/wiki#12-restrictions-on-use
[otherImplementations]: https://github.com/jim-b/ECCSI-SAKKE/wiki#13-other-implementations

[mikeySakke]: https://github.com/jim-b/ECCSI-SAKKE/wiki#2-mikey-sakke-overview

[architecture]: https://github.com/jim-b/ECCSI-SAKKE/wiki#3-architecture
[designDecisions]: https://github.com/jim-b/ECCSI-SAKKE/wiki#31-design-decisions
[softwareStructure]: https://github.com/jim-b/ECCSI-SAKKE/wiki#32-software-structure

[building]: https://github.com/jim-b/ECCSI-SAKKE/wiki#4-building-the-project
[displayOptions]:https://github.com/jim-b/ECCSI-SAKKE/wiki#41-display-options

[doxygen]: https://github.com/jim-b/ECCSI-SAKKE/wiki#5-doxygen

[apis]: https://github.com/jim-b/ECCSI-SAKKE/wiki#6-apis
[eccsiAPI]: https://github.com/jim-b/ECCSI-SAKKE/wiki#61-eccsi-api
[eccsiSign]: https://github.com/jim-b/ECCSI-SAKKE/wiki#611-eccsi-sign
[eccsiVerify]: https://github.com/jim-b/ECCSI-SAKKE/wiki#612-eccsi-verify
[eccsiValidateSSK]: https://github.com/jim-b/ECCSI-SAKKE/wiki#613-validate-ssk

[sakkeAPI]: https://github.com/jim-b/ECCSI-SAKKE/wiki#62-sakke-api
[sakkeCreateSED]: https://github.com/jim-b/ECCSI-SAKKE/wiki#621-create-sed
[sakkeExtractSSV]: https://github.com/jim-b/ECCSI-SAKKE/wiki#622-extract-ssv
[sakkeValidateRSK]: https://github.com/jim-b/ECCSI-SAKKE/wiki#623-validate-rsk

[msDatabaseAPI]: https://github.com/jim-b/ECCSI-SAKKE/wiki#63-ms-database-api
[communityManagement]: https://github.com/jim-b/ECCSI-SAKKE/wiki#631-community-management
[communityGetFunctions]: https://github.com/jim-b/ECCSI-SAKKE/wiki#632-community-get-functions
[userManagement]: https://github.com/jim-b/ECCSI-SAKKE/wiki#633-user-management
[userGetFunctions]: https://github.com/jim-b/ECCSI-SAKKE/wiki#634-user-get-functions

[toDo]: https://github.com/jim-b/ECCSI-SAKKE/wiki#7-to-do
[contactDetails]: https://github.com/jim-b/ECCSI-SAKKE/wiki#8-contact-details