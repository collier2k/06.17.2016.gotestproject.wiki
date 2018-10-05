# Determination of architectural integration from enterprise applications to blockchain network.

|  **Subject Area:**                 |
|------------------------------------|
| Enterprise Application Integration |

### Issue or problem statement  
  
* Applications/systems/users need a way to interact with the Hyperledger Fabric based Blockchain network. This would be for purpose of: committing transactions to the ledger, querying transactions from the ledger, receive notification of events that occur within the ledger.  
* Currently within Fabric 1.1 GA, Node SDK and Java SDK are the two available options for integration with the Hyperledger Fabric Blockchain network.  
* The request could come from systems/applications that uses message queues (e.g WebSphere MQ), Standard based application servers (e.g WebSphere), Orchestration middleware (e.g IBM BPM), Integration tools (e.g IBM App connect enterprise). 
* The request payload could be in JSON, XML, SAP IDOC, COBOL copybook, SWIFT, HL7 v2 or any application specific format.  
* The invocation pattern from enterprise applications could be synchronous request/response or asynchronous request/response.  

### Assumptions
N/A

### Motivation
N/A     

### Alternatives
  
#### 1. Use Fabric Node SDK/ Java SDK  
   Develop integration using Hyperledger Fabric or Fabric Composer APIs. Client applications exchange data with Hyperledger Fabric by invoking the REST APIs running in NodeJS or Java application servers.  
     
   * Advantages: Easy to develop where the integration requirements are not complex. Ideal for synchronous request/response JSON Hyperledger Fabric Blockchain invocations.   
   * Trade offs: 
       * Addressing different payload transformations e.g HL7 v3 XML to Hyperledger Fabric JSON format will require transformation logic in the SDK layer. For one or two types of messages e.g (ORD HL7 v2 or SWIFT MT 101) this might be ok but this will soon get complex if more types are required to be handled. 
       * The choice of using Node or Java Fabric SDK may be limited to the middleware forwarding fabric invocations. e.g IBM MQ does not provide for Node JS MQ client APIs.
       * Transformation logic is generally CPU intensive and this will affect performance if Fabric Node SDK is used  

#### 2. Use Fabric Node/ Java SDK + Integration Middleware  
   Develop integration using Hyperledger Fabric SDK along with standards based integration middleware (e.g. IBM App connect enterprise formerly IBM Integration Broker). Client applications invoke blockchain transactions by using integration middleware and integration middleware use supported Fabric SDKs to invoke Hyperledger Fabric.  
   <img src="../images/eai.png" align="middle"/>
     
   * Advantages: This approach can address complex payload transformations and invocation patterns by leveraging the integration middleware capabilities  
   * Trade offs: 
       * Requirement of additional software in the architecture
       * Skill requirements required for delivery increases
	   * DevOps will not be straight forward and will require co-ordination from various teams apart from different Git repositories
	   * With IBM Blockchain and a on-premise middleware solution there could be connectivity issues (testing might be required to rule out any connectivity issues) 

There are multiple options or patterns available when using the integration middleware to connect enterprise applications with the blockchain. The points below can help guide an architect in selecting one (or more) patterns for each organizational participant.
* Option 1: The integration middleware is run performs dedicated integration for one organizational participant, while running on-premise/cloud. In situations where private data is exchanged and the business needs indicate such a need, this option may be more suitable. It comes with higher cost to join and operate for the participant. 
* Option 2: The integration middleware is run on shared infrastructure in a cloud environment, where integration infrastructure is shared amongst multiple participants.This can be implemented at a lower cost than Option 1 because the same integration core is re-used. This is suitable for environments where data models are fairly well standardized and 
* Option 3:  
   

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

