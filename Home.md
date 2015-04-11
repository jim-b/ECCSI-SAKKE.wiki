# ECCSI-SAKKE
***
#Overview
This work was a personal project to try and understand how the cryptography, often referred to as Mikey Sakke,  described in RFCs 6507, 6508 and 6509 worked. I had a few personal goals for this development:

* Produce a simple, easy to build, 'C' implementation using OpenSSL.
* To make it as clear as possible, by reference out to the RFCs (6507-6509), where specific calculations were described and expected results were indicated, so that these could be checked i.e. A learning exercise/ tool, useful to others trying to understand what is going on internally.
* To only implement ECCSI and SAKKE. As shown in 'High Level System View" (below) my personal view is that there are many potential uses for technology, and not just for Multimedia. Isolating this part, the cryptography, from _Key distribution_ and _Peer interaction_ would allow others to build many applications using it, as required. Additionally, this goal set sensible bounds for this project; As an individual I could not possibly hope to implement this Cryptography and a secure media application (possibly on several platforms) and a Key Management mechanism (e.g. KMS) within the timescale available to me (~3 months). 

There was an existing PoC (Proof of Concept) implementations which was invaluable to me in this project, for cross checking expected values. I have **a great deal** of respect for the people who worked on this. If you get the chance to check out that version, you can find it here [Secollab's Mikey-Sakke implementation](https://bitbucket.org/secollab/libmikey-sakke/wiki/Home).

You can use this code for free under the Apache 2.0 License.

# Mikey Sakke
***
# High Level System view
The diagram below shows how the ECCSI/ SAKKE Crypto library that has been produced _might_ be used in multiple applications. It expresses a personal opinion, I do not know that any further ideas, other than Secure Multimedia, have been, or are being, considered.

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
####Create an ECCSI signature for the specified message.
```
uint8_t eccsi_sign(
    const uint8_t  *message,
    const size_t    message_len,
    const uint8_t  *user_id,
    const size_t    user_id_len,
    const uint8_t  *community,
    const uint8_t  *j_random,
    const size_t    j_random_len,
    uint8_t       **signature,
    size_t         *signature_len);
```

####Verifies an ECCSI signature following the Actions described in section 5.2.2 of RFC 6507.
```
uint8_t eccsi_verify(
    const uint8_t  *message,
    const size_t    message_len,
    const uint8_t  *signature,
    const size_t    signature_len,
    const uint8_t  *userId,
    const size_t    userIdLength,
    const uint8_t  *community);
```

####Validate a received (from KMS) SSK (RFC 6507 Section 5.1.2)
```
uint8_t eccsi_validateSSK(
    const uint8_t  *user_id,
    const size_t    user_id_len,
    const uint8_t  *community,
    const uint8_t  *SSK,
    const size_t    SSK_len,
    const uint8_t  *KPAK,
    const size_t    KPAK_len,
    const uint8_t  *PVT,
    const size_t    PVT_len,
    uint8_t       **hash,
    size_t         *hash_len);
```
***
# SAKKE API

####Create SAKKE encapsulated data. This includes SSV (Shared Secret Value). Described in RFC6508 Section 6.2.1.
```
uint8_t sakke_generateSakkeEncapsulatedData(
    uint8_t       **encapsulated_data,
    size_t         *encapsulated_data_len,
    const uint8_t  *user_id,
    const size_t    user_id_len,
    const uint8_t  *community,
    const uint8_t  *ssv,
    const size_t    ssv_len);
```
####Extract SSV (Shared Secret Value) from SED( Sakke Encapsulated Data). Described in Section 6.2.2 of RFC 6508.
```
uint8_t sakke_extractSharedSecret(
    const uint8_t  *SED,
    const size_t    SEDLength,
    const uint8_t  *userId,
    const size_t    userIdLength,
    const uint8_t  *community,
    uint8_t        **ssv,
    size_t          *ssvLength);
```
####Validates the RSK provided by the KMS for use by this user. See Section 6.1.2 (para 2) of RFC6508.
```
uint8_t sakke_validateRSK(
    const uint8_t *user_id,
    const size_t   user_id_len,
    const uint8_t *community,
    const uint8_t *RSK,
    const size_t   RSK_len);
```
***
# Database API