You can run TCPProbe as service and load the targets in different ways:

1. Configuration
2. Command Line, through gRPC
3. gRPC with you favorite language

### Configuration
```bash
tcpprobe -config file.yaml
```

sample configuration
```yaml
targets:
  - addr: 192.168.10.5:80
    interval: 10s
    labels:
      pop: London
  - addr: 172.16.16.7:22
    interval: 20s
    labels:
      pop: Los_Angeles
```

### Command Line, through gRPC
```bash
tcpprobe -grpc
```
Add target(s)
```bash
tcpprobe add 192.168.10.5:80
```
Delete target
```bash
tcpprobe del 192.168.10.5:80
```
*With -grpc-addr option you can connect to the remote service and add/del targets.

### gRPC
check TCPProbe [gRPC page](grpc)

