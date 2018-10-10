# Authenticating and Authorizing access to blockchain solutions  

***
|  **Subject Area:**           |
|------------------------------|
| Identity & Access Management |
***
  
### Assumptions  
N/A  
  
***
### Motivation  
N/A  
  
***
### Issue or Problem Statement  
  
Within a Blockchain solution, each participant needs to ensure that valid identities and roles have access to the Blockchain solution. Valid identities can be of two kinds:  
  
* Organizational identities (people, systems) that must be authenticated and authorized to access the Blockchain solution. Organizational identities usually already exist within an organization. Relevant organization specific roles also exist in the organization’s context.  Organizational roles are used to authorize actions against the organization’s enterprise systems.   
* Blockchain identities (by means of Ecerts) are used to perform actions on the blockchain, such as executing smart contracts.  Blockchain solution specific roles also exist and are meaningful in context of the relevant Blockchain solution.   

These two identities and roles do not necessarily map one to one. How can authentication and authorization of identities be performed in these two contexts: Organization level and Blockchain solution level?

![](https://github.ibm.com/BlockchainAB/BlockchainArchitectureDecisions/blob/docs/images/ad-idm-002.identity.management.structure.on.blockchain.png)
  
***

### Organizational Identities

Signing into a blockchain application requires using an Identity Provider (IdP). The Identity provider is responsible for verifying the organizational user's credentials, and securely passing the information to the application concerning who it is interacting with. The Identity provider is responsible for management and verification of credentials, as well as performing Strong Authentication.
Blockchain solutions often have an application tier that integrates with the chaincode deployed onto the network (i.e. endorsers on a channel) through an integration tier.  The application tier may be common to all participants (e.g. a Web front end developed for the Blockchain solution), or could be custom for each participant.  In either case, such an application can authenticate and authorize organizational identities (users, systems) through following means:
* Option 1. Authenticate and authorize the users through the participant’s local Identity Provider (e.g. IBM Security Directory Server, Microsoft AD etc.) integrated with the blockchain solution. Risk based Multi-Factor Authentication(MFA) and existing SSO mechanism may also be used. 
* Option 2. Authenticate and Authorize users through the IBM Cloud Identity Service (CIS). CIS can integrate with participant’s cloud based or on-premises directory service. IBM CIS also support Multi-Factor Authentication and Single Sign-On. 

The User Authentication comprises the CIS or Local IdP service that protects the sensitive resources and offers MFA Authentication.  Once the end-user is successfully logged, they will have access to the application functionality based on their entitlements. Participants may use the same or different strategies (SAML & OIDC) from their IdP, although CIS only uses SAML2.

### Mapping Organizational Identity to Blockchain Identity 
  
Applications access/invoke chaincode through an integration tier that exposes REST endpoints. The integration tier is responsible for mapping the organizational identity to Blockchain identity (using Node.js SDK). The blockchain identity is used to access/invoke deployed chaincode.  The following approaches can be considered for mapping organizational identity to blockchain identity.

* Option 1. If there is a business need to associate blockchain transactions with the actual user that was authenticated at the application level, you can generate a blockchain identity (private key and public certificate) for each user. For instance, if the solution has 10k users, then you would generate 10k blockchain identities as a way to correlate each one of the individual users to blockchain identities.  Note that this can result in significant management complexity if high volume of certificates (and keys) need to be issued and managed.  An offering/service that could help with the implementation of this approach is Blockchain Solution Manager (which is coupled with the [Blockchain Document Store](https://console.bluemix.net/docs/services/blockchain-document-store/service-overview.html#service-overview)).  Care must be taken to ensure that user certificates do not contain any identifiable information, since the public key certificate used for signing transactions will be included on the ledger and can lead to inadvertent disclosure of the user's identity.

Hyperledger Fabric includes a default implementation of a CA (called fabric-ca) which can be used to provide credentials for an MSP. (If Fabric CA is used, Fabric CA currently does not support SSO or identity federation.) 
Every endorsement peer, ordering node and client application on a Fabric network is permissioned using credentials from their membership services provider. These credentials include a private key (for signing transactions) and a x.509 certificate for identity (eCert), and these are stored locally within a key/trust store (also known as the local MSP). This local key/trust store includes several folders for storing additional cryptographic material, such as trusted root-ca certificates, trusted administrator certificates and more.


2. Multiple organizational identities could be mapped to a coarser grained Blockchain identity  (e.g. Ecert issued to a system/process/line of business etc.). This approach is simple, however does not support non repudiation in cases transactions needs to be attributable to specific users (although user information could still be capture as part of transaction payload). 

### Alternative 3  
  
The integration tier needs to map Blockchain identities to appropriate Blockchain solution roles for authorization.  User role information can be passed to chaincode to make fine grained authorization decisions. Currently the only way to do this is via transient field or as part of operation signature both of which are not preferred approaches.  Transaction certificates (Tcerts - One-time use certificates per transaction) support in future will enable attribute based ACL. 

### Alternative 4  
  
Onboarding and management of organizational identities, Blockchain identities, relevant keys & certificates,  and performing authentication and authorization of transactions based on such identities and roles (organizational and Blockchain solution specific roles) can be quite challenging within a large business network. IBM’s Membership Management & Onboarding offers a solution.
  
***
### Justification
N/A  

### Implications
N/A  

| Derived requirements |
|----------------------|
| N/A                  |

| Related decisions |
|-------------------|
| N/A |

