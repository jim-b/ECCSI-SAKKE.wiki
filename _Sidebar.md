# Contents
1. [Overview][overview]<br>
  1.1.  [High Level System View][highLevelSystemView]<br>
  1.2.  [Restrictions on use][restrictionsOnUse]<br>
  1.3.  [Other Implementations][otherImplementations]<br>
2. [Mikey Sakke][mikeySakke]<br>
3. [Architecture][architecture]<br>
  3.1.  [Design Decisions][designDecisions]<br>
  3.2.  [Software Structure][softwareStructure]<br>
4. [APIs][apis]<br>
  4.1.  [ECCSI API][eccsiAPI]<br>
    4.1.1. [ECCSI Sign][eccsiSign]<br>
    4.1.2. [ECCSI Verify][eccsiVerify]<br>
    4.1.3. [Validate SSK][validateSSK]<br>
  4.2.  [SAKKE API][sakkeAPI]<br>
    4.2.1. [Create SAKKE Encapsulated Data][createSED]<br>
    4.2.2. [Extract Shared Secret][extractSSV]<br>
    4.2.3. [Validate SSK][validateSSK]<br>

[overview]: https://github.com/jim-b/ECCSI-SAKKE/wiki#1-project-overview
[highLevelSystemView]: https://github.com/jim-b/ECCSI-SAKKE/wiki#11-high-level-system-view
[restrictionsOnUse]: https://github.com/jim-b/ECCSI-SAKKE/wiki#12-restrictions-on-use
[otherImplementations]: https://github.com/jim-b/ECCSI-SAKKE/wiki#13-other-implementations
[mikeySakke]: https://github.com/jim-b/ECCSI-SAKKE/wiki#2-mikey-sakke
[architecture]: https://github.com/jim-b/ECCSI-SAKKE/wiki#3-architecture
[designDecisions]: https://github.com/jim-b/ECCSI-SAKKE/wiki#31-design-decisions
[softwareStructure]: https://github.com/jim-b/ECCSI-SAKKE/wiki#32-software-structure
[apis]: https://github.com/jim-b/ECCSI-SAKKE/wiki#4-apis
[eccsiAPI]: https://github.com/jim-b/ECCSI-SAKKE/wiki#41-eccsi-api
[eccsiSign]: https://github.com/jim-b/ECCSI-SAKKE/wiki#411-eccsi-sign
[eccsiVerify]: https://github.com/jim-b/ECCSI-SAKKE/wiki#412-eccsi-verify
[validateSSK]: https://github.com/jim-b/ECCSI-SAKKE/wiki#413-validate-ssk
[sakkeAPI]: https://github.com/jim-b/ECCSI-SAKKE/wiki#42-sakke-api
[createSED]: https://github.com/jim-b/ECCSI-SAKKE/wiki#421-create-sakke-encapsulated-data
[extractSSV]: https://github.com/jim-b/ECCSI-SAKKE/wiki#422-extract-shared-secret
[validateSSK]: https://github.com/jim-b/ECCSI-SAKKE/wiki#423-validate-rsk