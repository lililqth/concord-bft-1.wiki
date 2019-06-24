ReplicaImp.cpp
Upon receiving client request
```
void ReplicaImp::onMessage(ClientRequestMsg* m) {
    LOG_INFO_F("Size of client message is %d", sizeof(m));
    tryToSendPrePrepareMsg()
}
```

Send preprepare message, the batchingLogic is set to false, batchsize=1
```c++
void ReplicaImp::tryToSendPrePrepareMsg(bool batchingLogic){
    batchingLogic = false;
    LOG_INFO_F("Size of preprepare message is %d", sizeof(pp));
}
```

Upon receiving preprepare message
```c++
void ReplicaImp::onMessage(PrePrepareMsg* msg) {
    LOG_INFO_F(GL, "Node %d received PrePrepareMsg from node %d for seqNumber %" PRId64 " (size=%d)",
    sendPartialProof(seqNumInfo);
    LOG_INFO_F("Size of received preprepare message is ", sizeof(msg));
}
```
Transaction execution

```C++
void ReplicaImp::executeReadWriteRequests(const bool requestMissingInfo) {
LOG_INFO_F(GL,
             "Calling to executeReadWriteRequests(requestMissingInfo=%d)",
             (int)requestMissingInfo);
}
```