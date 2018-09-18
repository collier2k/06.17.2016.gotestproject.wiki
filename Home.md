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

For this discussion, an architect needs to understand the data privacy mechanisms offered by Hyperledger Fabric 1.1.+ outlined by [_Weed et al_](https://www.ibm.com/developerworks/cloud/library/cl-blockchain-private-confidential-transactions-hyperledger-fabric-zero-knowledge-proof/index.html). The primary mechanisms relevant to this discussion include Channels and Private data collections. 

***
### Assumptions
* The business network includes companies that do business in countries that have data residency regulations.  


***
### Motivation
* Data residency regulations such as GDPR data protection regulations that can have a material impact on blockchain solution design
    
***

### Alternatives
  
#### 1. Design blockchain solution using channels to achieve data residency compliance through channel based segregation  

Channels offer a segregation mechanism that are configured with access policies that govern access to the channel’s resources (chaincodes, transactions, and ledger state), thus preserving the privacy and confidentiality of information exclusively within the nodes that are in the channel.  From a data residency perspective, channels are useful in cases where a subgroup of the blockchain network’s participants are resident within the same data residency jurisdiction.  While channel based solution meets data residency by having all peers within a channel reside in the same jurisdiction, its important to understand the role of the orderer in this kind of a design. Orderers provide the ordering of transactions across channels and can provide services to more than one channel. All transaction ordering is done via the orderers. Therefore, this solution only works if the orderer can be designed to reside in the same jurisdiction as the peers.   

   * Advantages: Simpler to implement and provides an elegant solution to data residency requirements.

   * Trade offs: Only works as long as the orderer can be designed to co-locate in the same jurisdiction as the peers. 

#### 2. Utilize private data collections to enforce data residency  
A private data collection defines a subset of organizations, on a channel, that can keep transaction data private from other organizations in that same channel.  Only peers within organizations that are members of the private data collection will hold the data associated with that collection.  The private transaction data is kept separate from the ledger and world state. Therefore, private data is not stored in the ledger or world state; instead it is stored on a separate database for that specific collection.  From a data residency perspective, its key to note that private data is not disseminated through the ordering service but through point to point gossip protocol between peers.  When designing a blockchain solution subject to data residency, it is therefore important to ask if there are data residency restrictions on data that will flow through the orderer, compared to the location of the orderer.  Any data subject to such regulations must be implemented using private data collections, so that exchange takes place via Gossip.  

   * Advantages: Provides the only compliant solution when there are data residency constraints that prevent flow of data through an orderer based on its location. 

   * Trade offs: More complicated to implement and requires more effort on part of the solution developer to implement. 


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
