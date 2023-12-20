- System chaincodes are intended to be invoked by a client rather than by a user chaincode. 
    - Invoking from a user chaincode may cause deadlocks. [See here](https://jira.hyperledger.org/browse/FAB-15285)
# lifecycle
- QueryInstalledChaincode/s would not change even after removal source archive. It will be refreshed after restarting peer.
