Copy to servers

```
rsync -e "ssh -p 52177" -ravzh  ./*  hkucs@127.0.0.1:~/Migration/qiji/blockchain-perf/benchmark/sbft/data/concord-bft
```


Throughput on server
```
cat server_heming-rdma2_0 | grep "Thruput"
 02:16:19.126 SHRES:    ReadOnlyThruput =    0.26       WriteThruput =    0.92
```

Latency 
```
cat server_heming-rdma2_0 | grep -E "Sending PrePrepareMsg|executeReadWriteRequests"
```