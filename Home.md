# Personally Identifiable Information (PII) and GDPR - Patterns and Guidelines

***
|  **Subject Area:**      |
|-------------------------|
|    Data Storage         |

***
### Issue or Problem Statement  
  * General Data Protection Regulation (GDPR) became European Union (EU) law on 25th May 2018. It applies to organizations operating within the EU, also applies to organizations outside the EU who offer goods/services to EU individuals. Violations can result in fines of €20m or 4% of global revenues (whichever is greater)

* GDPR aims to give EU citizens and residents control of their Personal Data (PD) by:
  - Providing easier access to their data
  - Ensuring data portability between service providers
  - Right to erasure (“right to be forgotten”)
  - Right to know when their PD has been hacked
  - PD means “any information relating to an identified or identifiable natural person who can be identified, directly or indirectly, by reference to an identifier (e.g. name, identification number, location data, online identifier, one or more factors specific to the physical, physiological, genetic, mental, economic, cultural or social identity of that natural person)”
  - The “right to erasure” has deep impacts on the definition of blockchain solutions because blockchains are an “append only” system, so it is not possible to erase data stored in it and data immutability is a key and desired characteristic of such solutions
 
* With GDPR as regulatory background, when storing PD within a Blockchain-based solution that needs to be compliant with GDPR, an architect must  guarantee data security and privacy in accordance with GDPR regulations. 

* This architectural decision captures the different considerations and alternatives when using Hyperledger Fabric v1.1 as the blockchain platform.

* For this discussion, an architect needs to understand the block structure of a Hyperledger Fabric block

![Hyperledger Fabric v1.1 Block Structure](https://github.com/collier2k/06.17.2016.gotestproject/blob/master/ad.004.hyperledger.fabric.v1.1.block.structure.png)

In the Hyperleder Fabric block structure shown above, there are a number of fields that can contain PD, summarized in the following table.

| Field | Description |
| --- | --- |
| Proposal payload | These are the transaction input arguments. |
| Client certificate | If the client certificate is individual to a Data Subject then it could be considered PD. |
| Key | The key written to or read from the world state. If PD is used in the key name then it will be included here.|
| Value | The value of any keys written to the world state. If PD is used in the key value then it will be included here. |
| Events | Events emitted from chaincode could include PD. |
| Chaincode response | Any response from invoking the chaincode could include PD. |

***
### Assumptions
* The business network includes companies that does business in the EU in some way, shape or form.  Considering that data security and privacy are going to be more relevant worldwide, this architectural decision should be evaluated anyway.

* Participats in a permissioned blockchain receive certificates. It is assumed that endorser and orderer certificates are issued to an organization and do not include PD.

***
### Motivation
* GDPR regulations went live on May 25, 2018. Organizations that fail to comply can suffer global impact and large financial penalties. For each significant breach or failure to comply, the fines can be up to 20 million euros or 4% of global annual turnover. 
* GDPR can be viewed as applying to any PD that can identify data subjects, regardless of where that data is stored or processed in the world. Data subjects can be viewed as any residents in Europe, wherever their data is in the world.
    
***

### Alternatives
  
#### 1. Store Personally Identifiable Data off-chain  
   The only approach is to store PD in full compliance with GDPR regulations is an off-chain mutable data storage. In this approach, the on-chain stores only proofs of the PD on the blockchain with hashes linking to PD (all hashes must be salted to avoid dictionary attacks or rainbow-style attacks). This is shown in the Figure below.

![Off-chain data storage](https://github.com/collier2k/06.17.2016.gotestproject/blob/master/ad.004.off-chain.data.storage.png)

   * Advantages: The PD can be deleted at any point from the data store(s). This provides compliance with GDPR.

   * Trade offs: This is really the only solution that provides full GDPR compliance. 

#### 2. Store Personal Data in Private State (SideDB)  
This alternative requires Fabric v1.1 or above.  Another possible solution has been proposed/used in the past:  To send PD in the transient part of a blockchain transaction save PD in private state and hashes on the blockchain.  PD is sent in the transient data field to the Smart Contract ([FAB 2450](https://jira.hyperledger.org/browse/FAB-2450)), data stored in private state, hashes are stored on the channel and writeset is stored in the private writeset storage ([FAB 1151](https://jira.hyperledger.org/browse/FAB-1151)).  This is shown in the Figure below.

![Store PD in Private State (SideDB) - Not GDPR Compliant](https://github.com/collier2k/06.17.2016.gotestproject/blob/master/ad.004.fab.1151.illustration.png)

 **This solution alternative is however not GDPR compliant**.  This is because FAB 1151 stores the private data writeset in storage similar to a blockchain. This private writeset storage cannot be deleted (other than a blockToLive policy on the collection) and therefore a request to erase PD cannot be processed.
    

#### 3. Encrypt PD stored on the blockchain  
With this alternative, the choice is to encrypt PD before being stored on blockchain.  Encryption is done using Public/Private Key pairs that must be secured in a mutable data store.  This alternative is shown in Figure below.

![Store PD in Private State (SideDB) - Not GDPR Compliant](https://github.com/collier2k/06.17.2016.gotestproject/blob/master/ad.004.pd.encryption.alternative.png)

  **Note that this alternative too is not GDPR compliant, as it is unproven for compliance with GDPR.**


***

### Justification
N/A  
  
### Implications
N/A  
  
| Derived requirements |
|----------------------|
| N/A                  |

| Related decisions    |
|----------------------|
|  *** To be filled in once we have numbering of architecture decisions  |
