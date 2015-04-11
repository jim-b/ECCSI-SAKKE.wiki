# 4. APIs
## 4.1. ECCSI API
###4.1.1. ECCSI Sign 
Create an ECCSI signature for the specified message.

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

###4.1.2. ECCSI Verify
Verify a signature following the actions described in section 5.2.2 of RFC 6507.

    uint8_t eccsi_verify(
        const uint8_t  *message,
        const size_t    message_len,
        const uint8_t  *signature,
        const size_t    signature_len,
        const uint8_t  *userId,
        const size_t    userIdLength,
        const uint8_t  *community);

###4.1.3. Validate SSK
Validate the SSK (Secret Signing Key) provided by the KMS (Key Management Server) for use by this user. See Section 6.1.2 (para 2) of RFC6508.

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
***
##4.2. SAKKE API
***
###4.2.1. Create SED
Create SED (Sakke Encapsulated Data) that includes SSV (Shared Secret Value). Described in RFC6508 Section 6.2.1.

    uint8_t sakke_generateSakkeEncapsulatedData(
        uint8_t       **encapsulated_data,
        size_t         *encapsulated_data_len,
        const uint8_t  *user_id,
        const size_t    user_id_len,
        const uint8_t  *community,
        const uint8_t  *ssv,
        const size_t    ssv_len);

###4.2.2. Extract Shared Secret 
Extract SSV (Shared Secret Value) from SED (Sakke Encapsulated Data). Described in Section 6.2.2 of RFC 6508.

    uint8_t sakke_extractSharedSecret(
        const uint8_t  *SED,
        const size_t    SEDLength,
        const uint8_t  *userId,
        const size_t    userIdLength,
        const uint8_t  *community,
        uint8_t        **ssv,
        size_t          *ssvLength);

###4.2.3. Validate RSK 
Validate the RSK (Receiver Secret Key) provided by the KMS (Key Management Server) for use by this user. See Section 6.1.2 (para 2) of RFC6508.

    uint8_t sakke_validateRSK(
        const uint8_t *user_id,
        const size_t   user_id_len,
        const uint8_t *community,
        const uint8_t *RSK,
        const size_t   RSK_len);

***
##4.3. Database API
***
###4.3.1. Community Management Functions

####4.3.1.1. Community Add
Add KMS certificate data for a new KMS (community). If the kms_uri (community) name exists the storage is deleted first.

    short msdb_communityAdd(
        const uint8_t *version,
        const uint8_t *cert_uri,
        const uint8_t *kms_uri, /* AKA community */
        const uint8_t *issuer,
        const uint8_t *valid_from,
        const uint8_t *valid_to,
        const short    revoked,
        const uint8_t *user_id_format, /* Optional */
        const uint8_t *pub_enc_key,
        const size_t   pub_enc_key_len,
        const uint8_t *pub_auth_key,
        const size_t   pub_auth_key_len,
        const uint8_t *kms_domain_list);

####4.3.1.2. Community Exists
Check whether the specified community exists.

    short    msdb_communityExists(
        const uint8_t *community);

####4.3.1.3. Community Delete
Delete specified community.

    short    msdb_communityDelete(
        const uint8_t *community);

####4.3.1.4. Community Purge
Delete all (purge) stored communities.

    short    msdb_communityPurge();

####4.3.1.5. Community List
Get a CSV (Comma Separated Value) list of stored communities.

    uint8_t *msdb_communityList();

####4.3.1.6. Community Count
The number of stored communities.

    uint16_t msdb_communityCount();

###4.3.2. Community Get Attribute Functions
Retrieve stored Secure Chorus attributes.

####4.3.2.1. Community Get Version
Get the stored version for the specified community. 

    short msdb_communityGetVersion(
        const uint8_t *community,
        uint8_t       *version);

####4.3.2.2. Community Get Cert URI
Get the stored CertUri for the specified community.

    short msdb_communityGetCertUri(
        const uint8_t *community,
        uint8_t       *cert_uri);

####4.3.2.3. Community Get KMS URI
Get the stored KmUri for the specified community.

    short msdb_communityGetKmsUri(
        const uint8_t *community,
        uint8_t       *kms_uri);

####4.3.2.4. Community Get Issuer
Get the stored Issuer for the specified community.

    short msdb_communityGetIssuer(
        const uint8_t *community,
        uint8_t       *issuer);

####4.3.2.5. Community Get Valid From
Get the stored ValidFrom for the specified community.

    short msdb_communityGetValidFrom(
        const uint8_t *community,
        uint8_t       *valid_from);

####4.3.2.6. Community Get Valid To
Get the stored ValidTo for the specified community.

    short msdb_communityGetValidTo(
        const uint8_t *community,
        uint8_t       *valid_to);

####4.3.2.7. Community Get Revoked
Get the stored Revoked indicator for the specified community.

    short msdb_communityGetRevoked(
        const uint8_t *community,
        short         *revoked);

####4.3.2.8. Community Get User ID Format
Get the stored UserIdFormat for the specified community.

    short msdb_communityGetUserIDFormat(
        const uint8_t *community,
        uint8_t       *user_id_format);

####4.3.2.9. Community Get Pub Enc Key
Get the stored PubEncKey (Z) for the specified community.
 
    short msdb_communityGetPubEncKey(
        const uint8_t *community,
        uint8_t       *Z);

####4.3.2.10. Community Get Pub Auth Key
Get the stored PubAuthKey (KPAK) for the specified community.
 
    short msdb_communityGetPubAuthKey(
        const uint8_t *community,
        uint8_t       *KPAK);

####4.3.2.11. Community Get KMS Domain
Get the stored KmsDomainList for the specified community.
 
    short msdb_communityGetKmsDomainList(
        const uint8_t *community,
        uint8_t       *domain_list);

###4.3.3. Community User Attribute Functions

####4.3.3.1. User Add
Add a user to the user store. If the user exists already that data entry is deleted first.
 
    uint8_t msdb_userAdd(
        const uint8_t *user_id,
        const size_t   user_id_len,
        const uint8_t *community,
        const uint8_t *ssk,
        const size_t   ssk_len,
        const uint8_t *rsk,
        const size_t   rsk_len,
        const uint8_t *hash,
        const size_t   hash_len,
        const uint8_t *pvt,
        const size_t   pvt_len);

####4.3.3.2. User Exists
Check whether the specified user exists.
 
    short    msdb_userExists(
        const uint8_t *user,
        const size_t   user_len,
        const uint8_t *community);

####4.3.3.3. User Delete
Delete a specified user within a community.
 
    short    msdb_userDelete(
        const uint8_t *user,
        const size_t   user_len,
        const uint8_t *community);

####4.3.3.4. User Purge
Delete all (purge) stored users.
 
    short    msdb_userPurge();

####4.3.3.5. User List
Get a CSV (Comma Separated Value) list of stored users.

    uint8_t *msdb_userList();

####4.3.3.5. User Count
Get the number of stored users.
 
    uint16_t msdb_userCount();

####4.3.3.6. User Get SSK
Get a specified user's SSK (Secret Signing Key).
 
    short    msdb_userGetSSK(
        const uint8_t *user_id,
        const size_t   user_id_len,
        const uint8_t *community,
        uint8_t       *ssk);

####4.3.3.7. User Get RSK
Get a specified user's RSK (Receiver Secret Key).
 
    short    msdb_userGetRSK(
        const uint8_t *user_id,
        const size_t   user_id_len,
        const uint8_t *community,
        uint8_t       *rsk);

####4.3.3.8. User Get Hash
Get a specified user's Hash.
 
    short    msdb_userGetHash(
        const uint8_t *user_id,
        const size_t   user_id_len,
        const uint8_t *community,
        uint8_t       *hash);

####4.3.3.9. User Get PVT
Get a specified user's PVT (Public Validation Token).
 
    short    msdb_userGetPVT(
        const uint8_t *user_id,
        const size_t   user_id_len,
        const uint8_t *community,
        uint8_t       *pvt);