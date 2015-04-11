# Contents
***
&nbsp;1. [Overview][overview]<br>
  &nbsp;&nbsp;&nbsp;1.1. [High Level System View][highLevelSystemView]<br>
  &nbsp;&nbsp;&nbsp;1.2. [Restrictions on use][restrictionsOnUse]<br>
  &nbsp;&nbsp;&nbsp;1.3. [Other Implementations][otherImplementations]<br>
&nbsp;2. [Mikey Sakke][mikeySakke]<br>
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
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.1.3. [Validate SSK][validateSSK]<br>
  &nbsp;&nbsp;&nbsp;6.2. [SAKKE API][sakkeAPI]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.2.1. [Create SED][createSED]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.2.2. [Extract Shared Secret][extractSSV]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.2.3. [Validate SSK][validateSSK]<br>
  &nbsp;&nbsp;&nbsp;6.3. [Database API][]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.3.1. [Community Management][communityManagement]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.3.1.1. [Community Add][]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.3.1.2. [Community Exists][]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.3.1.3. [Community Delete][]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.3.1.4. [Community Purge][]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.3.1.5. [Community List][]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.3.1.6. [Community Count][]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.3.2. [Community Get Attribute Functions][]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.3.2.1. [Community Get Version][]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.3.2.2. [Community Get Cert URI][]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.3.2.3. [Community Get KMS URI][]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.3.2.4. [Community Get Issuer][]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.3.2.5. [Community Get Valid From][]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.3.2.6. [Community Get Valid To][]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.3.2.7. [Community Get Revoked][]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.3.2.8. [Community Get User ID Format][]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.3.2.9. [Community Get Pub Enc Key][]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.3.2.10. [Community Get Pub Auth Key][]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.3.2.11. [Community Get KMS Domain][]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.3.3. [Community User Attribute Functions][]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.3.3.1. [User Add][]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.3.3.2. [User Exists][]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.3.3.3. [User Delete][]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.3.3.4. [User Purge][]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.3.3.5. [User List][]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.3.3.6. [User Count][]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.3.3.7. [User Get SSK][]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.3.3.8. [User Get RSK][]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.3.3.9. [User Get Hash][]<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.3.3.10. [User Get PVT][]<br>


[overview]: https://github.com/jim-b/ECCSI-SAKKE/wiki#1-project-overview
[highLevelSystemView]: https://github.com/jim-b/ECCSI-SAKKE/wiki#11-high-level-system-view
[restrictionsOnUse]: https://github.com/jim-b/ECCSI-SAKKE/wiki#12-restrictions-on-use
[otherImplementations]: https://github.com/jim-b/ECCSI-SAKKE/wiki#13-other-implementations

[mikeySakke]: https://github.com/jim-b/ECCSI-SAKKE/wiki#2-mikey-sakke

[architecture]: https://github.com/jim-b/ECCSI-SAKKE/wiki#3-architecture
[designDecisions]: https://github.com/jim-b/ECCSI-SAKKE/wiki#31-design-decisions
[softwareStructure]: https://github.com/jim-b/ECCSI-SAKKE/wiki#32-software-structure

[building]: https://github.com/jim-b/ECCSI-SAKKE/wiki#4-building-the-project
[displayOptions]:https://github.com/jim-b/ECCSI-SAKKE/wiki#41-display-options

[doxygen]: https://github.com/jim-b/ECCSI-SAKKE/wiki#5-doxygen

[apis]: https://github.com/jim-b/ECCSI-SAKKE/wiki#4-apis
[eccsiAPI]: https://github.com/jim-b/ECCSI-SAKKE/wiki#41-eccsi-api
[eccsiSign]: https://github.com/jim-b/ECCSI-SAKKE/wiki#411-eccsi-sign
[eccsiVerify]: https://github.com/jim-b/ECCSI-SAKKE/wiki#412-eccsi-verify
[validateSSK]: https://github.com/jim-b/ECCSI-SAKKE/wiki#413-validate-ssk
[sakkeAPI]: https://github.com/jim-b/ECCSI-SAKKE/wiki#42-sakke-api
[createSED]: https://github.com/jim-b/ECCSI-SAKKE/wiki#421-create-sed
[extractSSV]: https://github.com/jim-b/ECCSI-SAKKE/wiki#422-extract-shared-secret
[validateSSK]: https://github.com/jim-b/ECCSI-SAKKE/wiki#423-validate-rsk