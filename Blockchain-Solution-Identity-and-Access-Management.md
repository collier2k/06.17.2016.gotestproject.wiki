# Authenticating and Authorizing access to blockchain solutions


***
|  **Subject Area:**      |
|-------------------------|
|   Identity Management   |

***

### Status
In Progress / Complete

### Issue or Problem Statement
* Within a Blockchain solution, each participant needs to ensure that valid identities and roles have access to the Blockchain solution. 
* Valid identities can be of two kinds
  * Organizational identities (people, systems) that must be authenticated and authorized to
access the Blockchain solution.  Organizational identities usually already exist within an organization. Relevant organization specific roles also exist in the organization’s context.  Organizational roles are used to authorize actions against the organization’s enterprise systems.  
  * Blockchain identities (by means of Ecerts) are used to perform actions on the blockchain, such as executing smart contracts.  Blockchain solution specific roles also exist and are meaningful in context of the relevant Blockchain solution. 
* These two identities and roles do not necessarily map one to one. 
* How can authentication and authorization of identities be performed in these two contexts: Organization level and Blockchain solution level?

### Alternatives

#### 1. Option 1
Signing into the application requires using an Identity Provider (IdP). The Identity provider is responsible for verifying the user credentials, and securely passing the information to the application concerning who it is interacting with. It is the Identity provider who is responsible for management and verification of credentials, as well as performing Strong Authentication.
Blockchain solutions often have an application tier that integrates with the chaincode deployed onto the network (i.e. endorsers on a channel) through an integration tier.  The application tier may be common to all participants (e.g. a Web front end developed for the Blockchain solution), or could be custom for each participant.  In either case, such an application can authenticate and authorize organizational identities (users, systems) through following means:

Authenticate and authorize the users through the participant’s local Identity Provider (e.g. IBM Security Directory Server, Microsoft AD etc.) integrated with the blockchain solution. Risk based MFA and existing SSO mechanism may also be used.
Authenticate and Authorize users through the IBM Cloud Identity Service (CIS). CIS can integrate with participant’s cloud based or on- premises directory service. IBM CIS also support MFA and SSO.
The User Authentication comprises the CIS or Local IdP service that protects the sensitive resources and offers MFA Authentication. Once the end-user is successfully logged, they will have access to the web site functionality based on their entitlements. Participants may use the same or different strategies (SAML & OIDC) from their IdP, although CIS only uses SAML2.

#### 2. Option 2
Content goes here

#### N. Option N
Content goes here 

### Recommendation
Content goes here

### Related Architectural Decisions

| Related decisions    |
|----------------------|
|  Content goes here  |

### Decision

* Option selected:
* Rationale:
* Date:
* Participants:
* Implication(s):
