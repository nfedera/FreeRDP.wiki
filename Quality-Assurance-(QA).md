# Core

## Transport
### Client
**TS Gateway Tests**
- @awakecoding - please fill in the blanks
- thanks

### Server
**Verify that freerdp closes sockets from nego attempts**
- past issue: https://github.com/FreeRDP/FreeRDP/issues/2381
- Prepare a server that enforces RDP-security by setting Security Layer to "RDP", not "Negoatiate" and not "SSL(TLS1.0)". Depending on the OS this can be done via Group Policy, Remote Desktop Session Host configuration or by editing the registry.
- connect using just ```xfreerdp /v:servername ``` and don't specify any other options, especially not the /sec:xxx option.
- on the server, immediately after the connection, use tcpview or netstat to verify that the amount of established tcp connections on 3389 equals the amount of connected rdp clients.




# Virtual Channels