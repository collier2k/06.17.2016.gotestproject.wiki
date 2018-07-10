# Personally Identifiable Information (PII) and GDPR - Patterns and Guidelines

|  **Subject Area:**      |
|-------------------------|
|    Data Storage         |

### Issue or problem statement  
  * General Data Protection Regulation (GDPR) became European Union (EU) law on 25th May 2018. It applies to organizations operating within the EU, also applies to organizations outside the EU who offer goods/services to EU individuals. Violations can result in fines of €20m or 4% of global revenues (whichever is greater)

* GDPR aims to give EU citizens and residents control of their personal data by:
  - Providing easier access to their data
  - Ensuring data portability between service providers
  - Right to erasure (“right to be forgotten”)
  - Right to know when their personal data has been hacked
  - Personal data means “any information relating to an identified or identifiable natural person who can be identified, directly or indirectly, by reference to an identifier (e.g. name, identification number, location data, online identifier, one or more factors specific to the physical, physiological, genetic, mental, economic, cultural or social identity of that natural person)”
  - The “right to erasure” has deep impacts on the definition of blockchain solutions because blockchains are an “append only” system, so it is not possible to erase data stored in it and data immutability is a key and desired characteristic of such solutions
 
* With GDPR as regulatory background, when storing personal data within a Blockchain-based solution that needs to be compliant with GDPR, an architect must  guarantee data security and privacy in accordance with GDPR regulations. 

* This architectural decision captures the different considerations and alternatives when using Hyperledger Fabric v1.1 as the blockchain platform.

* First, an architect needs to understand the block structure of a Hyperledger Fabric block

![Hyperledger Fabric v1.1 Block Structure](https://github.com/collier2k/06.17.2016.gotestproject/blob/master/hyperledger.fabric.v1.1.block.structure.png)

In the Hyperleder Fabric block structure shown above, there are a number of fields that can contain personal data, summarized in the following table.

| Field | Description |
| --- | --- |
| Proposal payload | These are the transaction input arguments. |
| Client certificate | If the client certificate is individual to a Data Subject then it could be considered PD. |
| Key | The key written to or read from the world state. If PD is used in the key name then it will be included here.|
| Value | The value of any keys written to the world state. If PD is used in the key value then it will be included here. |
| Events | Events emitted from chaincode could include PD. |
| Chaincode response | Any response from invoking the chaincode could include PD. |



### Assumptions
* The business network includes companies that does business in the EU in some way, shape or form.  Considering that data security and privacy are going to be more relevant worldwide, this architectural decision should be evaluated anyway.


### Motivation
* GDPR regulations went live on May 25, 2018. Organizations that fail to comply can suffer global impact and large financial penalties. For each significant breach or failure to comply, the fines can be up to 20 million euros or 4% of global annual turnover. 
* GDPR can be viewed as applying to any personal data that can identify data subjects, regardless of where that data is stored or processed in the world. Data subjects can be viewed as any residents in Europe, wherever their data is in the world.
    

### Alternatives
  
#### 1. Direct Participation  
   The member organization is a direct participant in the network, meaning that it 'owns' or 'operates' a node on the network.  
     
   * Advantages: The organization will be direct member of the consortium giving its stake and influence in the overall governance and business model of the consortium.  In addition, the organization will have a stake in nature of solutions deployed and critical architecture decisions including how data privacy and confidentiality concerns are addressed (e.g. channel design). The organization needs to host its own peers and CA (either in Hybrid or SaaS deployment model).   
   * Trade offs: Key trade off is that member will bear both the initial onboarding and ongoing operational costs of participating in the network. The organization is subject to the legal, operational and governance frameworks of the consortium, e.g. SLA commitments, legal liabilities etc. 

#### 2. Indirect Participation  
   Organization participates indirectly in the consortium network through a direct/master organization.  The master organization will be responsible for interfacing with the Blockchain network on behalf of the indirect participants.  In other words, the indirect participant will reuse the peers and CA hosted by master organization.  
     
   * Advantages: Lowers the costs of participation in the network and reduces operational and management complexity for the indirect participant.  For instance, the master organization could be responsible for onboarding, key & cert management etc. However, master organization and consortium will need to consider any legal implications and potential liabilities that may arise (to master participant) due to actions of indirect participant on the network  
   * Trade offs: The master organization could use the same set of peers and channels for all indirect members.  This could cause concern from data privacy perspective since data for the indirect participant will be on the same channel with other indirect participants.   On the other hand, if the master organization creates a channel for each indirect participant, this could lead to significant operational complexity and costs for the master organization. In addition, the need for isolating the UI, transactions and data between the indirect members might dictate need to segregate indirect participants at user interface level, front end application level or even create separate Uis    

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
