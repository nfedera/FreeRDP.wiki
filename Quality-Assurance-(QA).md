# Core

## Transport

## Client-Transport

**TS Gateway Tests**
- @awakecoding - please fill in the blanks
- thanks

**Verify that freerdp closes sockets from nego attempts**
- past issue: https://github.com/FreeRDP/FreeRDP/issues/2381
- Prepare a server that enforces RDP-security by setting Security Layer to "RDP", not "Negoatiate" and not "SSL(TLS1.0)". Depending on the OS this can be done via Group Policy, Remote Desktop Session Host configuration or by editing the registry.
- connect using the command ```xfreerdp /v:servername ``` and don't specify any other options, especially not the /sec:xxx option.
- verify that xfreerdp prints out messages confirming that nego was retried
- on the server, immediately after the connection, use tcpview or netstat to verify that the amount of established tcp connections on 3389 equals the amount of connected rdp clients.
- on the client do the same, e.g. using the command ```lsof -i :3389```

**Automatic Reconnection**
- connect using the command ```xfreerdp /v:servername +auto-reconnect```
- in the session open Sysinternal's TCPView, right-click the corrct connection and select "Close Connection"
- verify that xfreerdp prints the message "Network disconnect", "Attempting reconnect (1 of 20)"
- in TCPView verify that the you got a new tcp connection (e.g. by comparing the remote port or the amount of packets)
- ideally you should not even notice the disconnect/reconnect inside the xfreerdp session


## Server-Transport

***


# Virtual Channels