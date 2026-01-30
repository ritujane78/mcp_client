# MCP Client

## Overview

This project is an **MCP client** that communicates with **MCP servers** using the following transport mechanisms:

- **STDIO**
- **SSE (Server-Sent Events)**

Currently, both the client and servers are running on **localhost**.

## Remote Server Configuration

If the MCP server is running on a different machine, update the following property:

```properties
spring.ai.mcp.client.sse.connections.janeproduction.url=http://localhost:8090
```

Replace `localhost` with the **IP address or hostname** of the machine where the MCP server is running.

## MCP Server Implementations

The MCP servers used by this client are available at the following locations:

- **STDIO-based MCP Server**: `https://github.com/ritujane78/mcp_server_stdio`
- **SSE-based MCP Server**: `https://github.com/ritujane78/mcp_server_remote`

Add a **mcp-servers.json** file in the resources , giving the commands and other details of the server.

## Spring AI Limitations

> **Note**  
> Spring AI currently does **not** support *streamable HTTP* for MCP communication.

## Logging

- `SimpleLoggerAdvisor` is enabled to provide **basic logging** for:
    - Incoming requests
    - Outgoing responses

This is useful for debugging and understanding MCP interactions.
