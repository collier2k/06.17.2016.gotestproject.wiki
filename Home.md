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

* Option 2. Multiple organizational identities could be mapped to a coarser grained Blockchain identity  (e.g. E-cert issued to a solution component/process/line of business etc.). This approach is simple, however it does not support non repudiation in cases transactions needs to be attributable to specific users (although you can achieve this indirectly by capturing user information as part of transaction payload - a common way to do this is to use an _updated_by_ field in the transaction payload). 

### Blockchain Solution Roles
  
The integration tier also needs to map Blockchain identities to appropriate Blockchain solution roles for authorization to execute blockchain transactions.  Blockchain user role information can be passed to chaincode to make fine grained authorization decisions, currently in the following ways:
* By passing role information via a transient field in the transaction payload (not a preferred approach)
* As part of operation signature (not a preferred approach)
* By leveraging Hyperledger Fabric Attribute-Based Access Control. This means that access control decisions regarding which user can execute which transactions, are based upon the user’s identity attributes. For example, a “changeMedicalRecord” operation exposed by a smart contract is only available to the record owner. (Attribute based Access Control is available in v1.1+).

In some solutions, business requirements may indicate that the transaction executor's identity to be unlinkable, meaning that they would be able to exchange assets and record transactions in the shared ledger without revealing the fact that they are transacting, with whom they transact, or the amount of the assets they are exchanging in their transactions. Unlinkable identity will be added to Hyperledger Fabric in the near future.

  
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

