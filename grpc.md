### gRPC integration

### Python

```
python3 -m grpc_tools.protoc -I../proto --python_out=. --grpc_python_out=. ../proto/tcpprobe.proto
```

```python
import grpc
import tcpprobe_pb2
import tcpprobe_pb2_grpc
from google.protobuf import json_format

if __name__ == '__main__':
    channel = grpc.insecure_channel('127.0.0.1:8082')
    stub = tcpprobe_pb2_grpc.TCPProbeStub(channel)
    stub.Add(tcpprobe_pb2.Target(
        addr="https://www.google.com", interval="10s"))
    for m in stub.Get(tcpprobe_pb2.Target(addr="https://www.google.com")):
        print(json_format.MessageToDict(m.metrics))
```