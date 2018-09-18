# Design for Data Residency

***
|  **Subject Area:**      |
|-------------------------|
|    Data Storage         |

***
### Issue or Problem Statement 

This architectural decision captures the issues and alternatives that must be considered to be compliant with data residency regulations as they may apply, when a blockchain solution built using Hyperledger Fabric v1.1+ as the blockchain platform.   

Data residency regulations vary by country and can affect the design of a blockchain solution.  In blockchain solutions where peers operate in more than one country, certain data protection regulations might prohibit the residency of data outside of country or regional jurisdiction. Depending on where peers and orderers are located geographically, certain privacy protection mechanisms offered by Fabric will act as a constraint on the solution design.

For example, the EU GDPR’s Data Residency requirements stipulate that organizations can neither store personal data of EU data subjects in, nor transfer it through, countries that do not enforce equivalent data protections. 

When designing a blockchain-based solution that needs to be compliant with data residency requirements, an architect must guarantee data residency in accordance with prevailing regulations. 

For this discussion, an architect needs to understand the data privacy mechanisms offered by Hyperledger Fabric 1.1.+ outlined by ([Weed et al](https://www.ibm.com/developerworks/cloud/library/cl-blockchain-private-confidential-transactions-hyperledger-fabric-zero-knowledge-proof/index.html). The primary mechanisms relevant to this discussion include channels and private data collections. 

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
  
#### 1. Design blockchain solution using channels to achieve data residency compliance through channel based segregation  
   In this approach, all data that is subject to residency requirements is transacted upon by peers and orderer within one channel.  This is shown in the Figure below.

![Off-chain data storage](images/ad.004.off.chain.data.storage.png)

   * Advantages: The PD can be deleted at any point from the data store(s). This provides compliance with GDPR.

   * Trade offs: This is really the only solution that provides full GDPR compliance. 

#### 2. Store Personal Data in Private State (SideDB)  
This alternative requires Fabric v1.1 or above.  Another possible solution has been proposed/used in the past:  To send PD in the transient part of a blockchain transaction save PD in private state and hashes on the blockchain.  PD is sent in the transient data field to the Smart Contract ([FAB 2450](https://jira.hyperledger.org/browse/FAB-2450)), data stored in private state, hashes are stored on the channel and writeset is stored in the private writeset storage ([FAB 1151](https://jira.hyperledger.org/browse/FAB-1151)).  This is shown in the Figure below.

![Store PD in Private State (SideDB) - Not GDPR Compliant](images/ad.004.fab.1151.illustration.png)

 **This solution alternative is however not GDPR compliant**.  This is because FAB 1151 stores the private data writeset in storage similar to a blockchain. This private writeset storage cannot be deleted (other than a blockToLive policy on the collection) and therefore a request to erase PD cannot be processed.
    

#### 3. Encrypt PD stored on the blockchain  
With this alternative, the choice is to encrypt PD before being stored on blockchain.  Encryption is done using Public/Private Key pairs that must be secured in a mutable data store.  This alternative is shown in Figure below.

![Store PD in Private State (SideDB) - Not GDPR Compliant](images/ad.004.pd.encryption.alternative.png)

  **This alternative too is not GDPR compliant, as it is unproven for compliance with GDPR.**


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
