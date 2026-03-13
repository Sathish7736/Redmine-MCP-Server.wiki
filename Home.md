Welcome to the Redmine-MCP-Server wiki!

**Redmine MCP Server – Setup Guide**


# Overview

> This project provides a Local MCP (Model Context Protocol) Server that connects Claude Desktop with Redmine.

> The MCP server exposes tools that allow Claude to interact with Redmine using natural language.



## Supported operations:
* Fetch issues

* Create issues

* Create documentation sticky notes

* Update issue status

* Add comments




# **Architecture**

Claude Desktop
      │
      │ MCP JSON-RPC
      ▼
Local MCP Server (Node.js)
      │
      │ HTTPS + Client Certificate
      ▼
Redmine REST API
https://mcs01.guixt.com



# **Requirements**



# **Setup Guide**

1. Create project directory

   mkdir C:\redmine-mcp

   cd C:\redmine-mcp

2. Initialize project
   
    npm init -y

3.  Install dependencies

    npm install axios @modelcontextprotocol/sdk



# **Claude Configuration**
 



