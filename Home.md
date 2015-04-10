# ECCSI-SAKKE
***
#Overview
This work was a personal project to try and understand how the cryptography, often referred to as Mikey Sakke,  described in RFCs 6507, 6508 and 6509 worked. I had a few personal goals for this development:

* Produce a simple, easy to build, 'C' implementation using OpenSSL.
* To make it as clear as possible, by reference out to the RFCs (6507-6509), where specific calculations were described and expected results were indicated, so that these could be checked i.e. A learning exercise/ tool, useful to others trying to understand what is going on internally.
* To only implement ECCSI and SAKKE. My personal view was, even given what some would perceive as the security _limitations_ of Mikey-Sakke (discussed in more detail below), there are still many potential benefits and possible uses for technology, and not just for Multimedia. Isolating this part, the cryptography, from _Key distribution_ and _Peer interaction_ would allow others to build applications using it, as required. Additionally, this goal set sensible bounds for this project; As an individual I could not possibly hope to implement this Cryptography and a secure media application (possibly on several platforms) and a Key Management mechanism (e.g. KMS) within the timescale available to me (~3 months). 

There was an existing PoC (Proof of Concept) implementations which was invaluable to me in this project, for cross checking expected values. I have **a great deal** of respect for the people who worked on this. If you get the chance to check out that version, you can find it here [Secollab's Mikey-Sakke implementation](https://bitbucket.org/secollab/libmikey-sakke/wiki/Home).

You can use this code for free under the Apache 2.0 License.

# Mikey Sakke
***
# System view
![](https://raw.githubusercontent.com/wiki/jim-b/ECCSI-SAKKE/images/ES_HighLevelSystemView1.png)
***
# Architecture
***
## Decisions
***
## Overview
***
# Software structure

![](https://raw.githubusercontent.com/wiki/jim-b/ECCSI-SAKKE/images/ES_CodeStructure1.png)

***
# ECCSI API
***
# SAKKE API
***
# Database API