Welcome to the Redmine-MCP-Server wiki!

**Redmine MCP Server – Setup Guide**


# Overview

> This project provides a Local MCP (Model Context Protocol) Server that connects Claude Desktop with Redmine.

> The MCP server exposes tools that allow Claude to interact with Redmine using natural language.



## Supported operations:
* Get_Redmine_issues

* Filter by projects,status of code review and assignee

* Filter individual performance

* Create sticky notes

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
 
claude_desktop_config.json

{
  "mcpServers": {
    "redmine": {
      "command": "C:\\Program Files\\nodejs\\node.exe",
      "args": [
        "C:\\redmine-mcp\\server.mjs"
      ]
    }
  }
}



# **server.mjs code**

```import axios from "axios";
import https from "https";
import fs from "fs";

import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import {
  ListToolsRequestSchema,
  CallToolRequestSchema
} from "@modelcontextprotocol/sdk/types.js";

console.error("Redmine MCP Server Starting...");

/* -----------------------------
   Redmine Configuration
----------------------------- */

const REDMINE_URL = "https://mcs01.guixt.com";
const API_KEY = "Your_API_Key";

/* -----------------------------
   Client Certificate
----------------------------- */

const httpsAgent = new https.Agent({
  key: fs.readFileSync("C:/redmine-mcp/client.key"),
  cert: fs.readFileSync("C:/redmine-mcp/client.crt"),
  rejectUnauthorized: false
});

/* -----------------------------
   MCP Server
----------------------------- */

const server = new Server(
  { name: "redmine-mcp", version: "1.0.0" },
  { capabilities: { tools: {} } }
);

/* -----------------------------
   TOOL LIST
----------------------------- */

server.setRequestHandler(ListToolsRequestSchema, async () => {

  console.error("Claude requested tool list");

  return {
    tools: [

      {
        name: "get_redmine_issues",
        description: "Fetch Redmine issues with pagination",
        inputSchema: {
          type: "object",
          properties: {
            limit: {
              type: "number",
              description: "Number of issues to fetch",
              default: 100
            },
            offset: {
              type: "number",
              description: "Pagination offset",
              default: 0
            }
          }
        }
      },

      {
        name: "create_redmine_issue",
        description: "Create a Redmine issue",
        inputSchema: {
          type: "object",
          properties: {
            project_id: { type: "string" },
            subject: { type: "string" },
            description: { type: "string" }
          },
          required: ["project_id","subject"]
        }
      },

      {
        name: "create_sticky_note",
        description: "Create documentation sticky note",
        inputSchema: {
          type: "object",
          properties: {
            project_id: { type: "string" },
            title: { type: "string" },
            content: { type: "string" }
          },
          required: ["project_id","title"]
        }
      },

      {
        name: "update_issue_status",
        description: "Update issue status",
        inputSchema: {
          type: "object",
          properties: {
            issue_id: { type: "number" },
            status_id: { type: "number" }
          },
          required: ["issue_id","status_id"]
        }
      },

      {
        name: "add_issue_comment",
        description: "Add comment to issue",
        inputSchema: {
          type: "object",
          properties: {
            issue_id: { type: "number" },
            comment: { type: "string" }
          },
          required: ["issue_id","comment"]
        }
      }

    ]
  };
});

/* -----------------------------
   TOOL EXECUTION
----------------------------- */

server.setRequestHandler(CallToolRequestSchema, async (request) => {

  const tool = request.params.name;
  const args = request.params.arguments || {};

  console.error("Tool called:", tool);

  try {

    /* -----------------------------
       GET ISSUES (Pagination)
    ----------------------------- */

    if (tool === "get_redmine_issues") {

      const limit = args.limit || 100;
      const offset = args.offset || 0;

      const response = await axios.get(
        `${REDMINE_URL}/issues.json?status_id=*&limit=${limit}&offset=${offset}&key=${API_KEY}`,
        { httpsAgent }
      );

      const issues = response.data.issues || [];

      return {
        content: [{
          type: "text",
          text: JSON.stringify({
            total: response.data.total_count,
            limit,
            offset,
            issues: issues.map(i => ({
              id: i.id,
              subject: i.subject,
              project: i.project?.name,
              status: i.status?.name,
              assigned_to: i.assigned_to?.name
            }))
          }, null, 2)
        }]
      };

    }

    /* -----------------------------
       CREATE ISSUE
    ----------------------------- */

    /*if (tool === "create_redmine_issue") {

      const response = await axios.post(
        `${REDMINE_URL}/issues.json?key=${API_KEY}`,
        {
          issue: {
            project_id: args.project_id,
            subject: args.subject,
            description: args.description
          }
        },
        { httpsAgent }
      );

      return {
        content: [{
          type: "text",
          text: JSON.stringify(response.data, null, 2)
        }]
      };

    }*/

    /* -----------------------------
   CREATE ISSUE
----------------------------- */

if (tool === "create_redmine_issue") {

  try {

    const response = await axios.post(
      `${REDMINE_URL}/issues.json?key=${API_KEY}`,
      {
        issue: {
          project_id: args.project_id,
          tracker_id: 1,
          status_id: 1,
          priority_id: 2,
          subject: args.subject,
          description: args.description || ""
        }
      },
      { httpsAgent }
    );

    return {
      content: [{
        type: "text",
        text: JSON.stringify({
          message: "Issue created successfully",
          issue_id: response.data.issue.id
        }, null, 2)
      }]
    };

  } catch (error) {

    console.error("Redmine API Error:", error.response?.data || error.message);

    return {
      content: [{
        type: "text",
        text: JSON.stringify(error.response?.data || error.message, null, 2)
      }]
    };

  }

}

    /* -----------------------------
       CREATE STICKY NOTE
    ----------------------------- */

    /*if (tool === "create_sticky_note") {

      const response = await axios.post(
        `${REDMINE_URL}/issues.json?key=${API_KEY}`,
        {
          issue: {
            project_id: args.project_id,
            subject: `📌 Sticky Note: ${args.title}`,
            description: args.content
          }
        },
        { httpsAgent }
      );

      return {
        content: [{
          type: "text",
          text: JSON.stringify({
            message: "Sticky note created",
            issue_id: response.data.issue.id
          }, null, 2)
        }]
      };

    }*/

    /* -----------------------------
   CREATE STICKY NOTE
----------------------------- */

if (tool === "create_sticky_note") {

  try {

    const response = await axios.post(
      `${REDMINE_URL}/issues.json?key=${API_KEY}`,
      {
        issue: {
          project_id: args.project_id,       // project identifier
          tracker_id: 1,                     // required tracker
          status_id: 1,                      // required status (New)
          priority_id: 2,                    // Normal priority
          subject: `📌 Sticky Note: ${args.title}`,
          description: args.content || "Sticky note created via MCP"
        }
      },
      { httpsAgent }
    );

    return {
      content: [{
        type: "text",
        text: JSON.stringify({
          message: "Sticky note created successfully",
          issue_id: response.data.issue.id,
          subject: response.data.issue.subject
        }, null, 2)
      }]
    };

  } catch (error) {

    console.error("Redmine API Error:", error.response?.data || error.message);

    return {
      content: [{
        type: "text",
        text: JSON.stringify(error.response?.data || error.message, null, 2)
      }]
    };

  }

}
    /* -----------------------------
       UPDATE STATUS
    ----------------------------- */

    if (tool === "update_issue_status") {

      await axios.put(
        `${REDMINE_URL}/issues/${args.issue_id}.json?key=${API_KEY}`,
        {
          issue: { status_id: args.status_id }
        },
        { httpsAgent }
      );

      return {
        content: [{
          type: "text",
          text: "Issue status updated"
        }]
      };

    }

    /* -----------------------------
       ADD COMMENT
    ----------------------------- */

    if (tool === "add_issue_comment") {

      await axios.put(
        `${REDMINE_URL}/issues/${args.issue_id}.json?key=${API_KEY}`,
        {
          issue: { notes: args.comment }
        },
        { httpsAgent }
      );

      return {
        content: [{
          type: "text",
          text: "Comment added"
        }]
      };

    }

  } catch (error) {

    console.error("Redmine API Error:", error.message);

    return {
      content: [{
        type: "text",
        text: error.message
      }]
    };

  }

});

/* -----------------------------
   START SERVER
----------------------------- */

const transport = new StdioServerTransport();

await server.connect(transport);

console.error("Redmine MCP Server Ready");




