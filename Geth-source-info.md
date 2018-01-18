### Geth entrypoint:

`cmd/geth/main.go`

```go
func main()
```
The above runs `init()` function, which runs `geth()` and starts node.

### Geth p2p:

Implemented Kademlia operations:
 - **PING** in `p2p/discover/udp.go`
```go
func (t *udp) ping(toid NodeID, toaddr *net.UDPAddr)
```

 - **FIND_NODE** in `p2p/discover/udp.go`
```go
func (t *udp) findnode(toid NodeID, toaddr *net.UDPAddr, target NodeID)
```

 - **STORE** not implemented
 - **FIND_VALUE** not implemented

