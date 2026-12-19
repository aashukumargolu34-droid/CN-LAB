# Computer Networks Lab

Small Python socket-programming exercises demonstrating DNS lookup, TCP file
transfer, and UDP client-server messaging. The programs use only Python's
standard library.

## Programs

| Program | Purpose |
| --- | --- |
| `first server program.py` / `first client program.py` | A TCP client sends a domain name to a server, which resolves it to IPv4 addresses using the machine's DNS configuration. |
| `tcp server.py` / `tcp client.py` | Transfers a file from the client to the server over TCP. The server saves received files in `received_files`. |
| `udp server.py` / `udp client.py` | Sends messages from a UDP client to a server, which replies with a receipt message. Enter `exit` to stop the demo. |

The dated PNG files in the repository are screenshots related to the lab work.

## Requirements

- Python 3
- Network access for the DNS lookup demo

No third-party packages are required.

## Run the demos

Start each server in its own terminal, then run its client in another terminal
from the project directory.

### DNS lookup over TCP

Terminal 1:

```powershell
python "first server program.py"
```

Terminal 2:

```powershell
python "first client program.py"
```

Enter a domain name when prompted. The server listens on `127.0.0.1:5000`.

### File transfer over TCP

Terminal 1:

```powershell
python "tcp server.py"
```

Terminal 2:

```powershell
python "tcp client.py"
```

Enter the path of a file to send. The server listens on port `5001` and writes
the received file to `received_files` (created automatically in the server's
current working directory).

### Messaging over UDP

Terminal 1:

```powershell
python "udp server.py"
```

Terminal 2:

```powershell
python "udp client.py"
```

The server listens on `127.0.0.1:5001`; enter messages in the client and type
`exit` to stop the demo.

## Network notes

The clients currently connect to `127.0.0.1`, so these examples are configured
for client and server running on the same computer. To run a client on another
computer, configure it to use the server's reachable IPv4 address and allow the
relevant port through the server's firewall. The file-transfer server binds to
`0.0.0.0` and listens on all network interfaces; use it only on a trusted
network.

These are educational examples, not production-ready network services.
