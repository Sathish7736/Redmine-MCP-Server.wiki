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


<img width="1026" height="507" alt="image" src="https://github.com/user-attachments/assets/e0815047-073d-40e3-8c72-f32cd0f6d52d" />



# **System Requirements**


<img width="1089" height="357" alt="image" src="https://github.com/user-attachments/assets/e3ebf8e8-0901-48e8-8559-46c1820d0a4b" />


# **Setup Guide**

1. Create project directory

   mkdir C:\redmine-mcp

   cd C:\redmine-mcp

2. Initialize project
   
    npm init -y

3.  Install dependencies

    npm install axios @modelcontextprotocol/sdk



# **Claude Configuration**

Claude → Settings → Developer → Local MCP Servers

Click Edit Config

C:\Users\<username>\AppData\Roaming\Claude\claude_desktop_config.json

# *claude_desktop_config.json*


<img width="938" height="407" alt="image" src="https://github.com/user-attachments/assets/d06eee7d-a882-4013-a3ac-2383c48996ff" />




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
   REDMINE CONFIG
----------------------------- */

const REDMINE_URL = "https://mcs01.guixt.com";
const API_KEY = "e70ef2ceb141a3a8e1cd252a7cb32e3ff0ae80f0";

/* -----------------------------
   CLIENT CERTIFICATE
----------------------------- */

const httpsAgent = new https.Agent({
  key: fs.readFileSync("C:/redmine-mcp/client.key"),
  cert: fs.readFileSync("C:/redmine-mcp/client.crt"),
  rejectUnauthorized: false
});

/* -----------------------------
   PROJECT CACHE
----------------------------- */

let projectCache = null;

/* -----------------------------
   RESOLVE PROJECT NAME → ID
----------------------------- */

async function resolveProjectId(projectInput) {

  if (!projectCache) {

    const response = await axios.get(
      `${REDMINE_URL}/projects.json?limit=1000&key=${API_KEY}`,
      { httpsAgent }
    );

    projectCache = response.data.projects || [];
  }

  const input = projectInput.toLowerCase();

  let match = projectCache.find(
    p => p.identifier?.toLowerCase() === input
  );

  if (match) return match.id;

  match = projectCache.find(
    p => p.name?.toLowerCase() === input
  );

  if (match) return match.id;

  const matches = projectCache.filter(
    p => p.name?.toLowerCase().includes(input)
  );

  if (matches.length === 1)
    return matches[0].id;

  if (matches.length > 1)
    throw new Error("Multiple projects matched.");

  throw new Error(`Project not found: ${projectInput}`);
}

/* -----------------------------
   MCP SERVER INIT
----------------------------- */

const server = new Server(
  { name: "redmine-mcp", version: "2.1.0" },
  { capabilities: { tools: {} } }
);

/* -----------------------------
   TOOL LIST
----------------------------- */

server.setRequestHandler(ListToolsRequestSchema, async () => {

  return {

    tools: [

      {
        name: "get_redmine_issues",
        description: "Fetch Redmine issues with filters",
        inputSchema: {
          type: "object",
          properties: {

            limit: { type: "number", default: 100 },
            offset: { type: "number", default: 0 },

            assigned_to: {
              type: "string",
              description: "Filter by assignee id"
            },

            created_after: { type: "string" },
            created_before: { type: "string" },

            updated_after: { type: "string" },
            updated_before: { type: "string" },

            closed_after: { type: "string" },
            closed_before: { type: "string" }

          }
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
      },

      {
        name: "get_time_entries",
        description: "Fetch Redmine time entries (work logs)",
        inputSchema: {
          type: "object",
          properties: {

            user_id: { type: "number" },

            project_id: { type: "string" },

            from_date: { type: "string" },
            to_date: { type: "string" },

            limit: { type: "number", default: 100 },
            offset: { type: "number", default: 0 }

          }
        }
      },

      {
        name: "get_project_members",
        description: "Retrieve members of a project",
        inputSchema: {
          type: "object",
          properties: {
            project_id: { type: "string" }
          },
          required: ["project_id"]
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

  try {

    /* -----------------------------
       GET REDMINE ISSUES
    ----------------------------- */

    if (tool === "get_redmine_issues") {

      const limit = args.limit || 100;
      const offset = args.offset || 0;

      let url = `${REDMINE_URL}/issues.json?status_id=*`;

      if (args.assigned_to)
        url += `&assigned_to_id=${args.assigned_to}`;

      if (args.created_after)
        url += `&created_on=>=${args.created_after}`;

      if (args.created_before)
        url += `&created_on=<=${args.created_before}`;

      if (args.updated_after)
        url += `&updated_on=>=${args.updated_after}`;

      if (args.updated_before)
        url += `&updated_on=<=${args.updated_before}`;

      if (args.closed_after)
        url += `&closed_on=>=${args.closed_after}`;

      if (args.closed_before)
        url += `&closed_on=<=${args.closed_before}`;

      url += `&limit=${limit}&offset=${offset}&key=${API_KEY}`;

      const response = await axios.get(url, { httpsAgent });

      const issues = response.data.issues || [];

      return {
        content: [{
          type: "text",
          text: JSON.stringify({
            total: response.data.total_count,
            issues: issues.map(i => ({
              id: i.id,
              subject: i.subject,
              project: i.project?.name,
              status: i.status?.name,
              assigned_to: i.assigned_to?.name,
              created_on: i.created_on,
              updated_on: i.updated_on,
              closed_on: i.closed_on
            }))
          }, null, 2)
        }]
      };
    }

    /* -----------------------------
       CREATE STICKY NOTE
    ----------------------------- */

    if (tool === "create_sticky_note") {

      const projectId = await resolveProjectId(args.project_id);

      const response = await axios.post(
        `${REDMINE_URL}/issues.json?key=${API_KEY}`,
        {
          issue: {
            project_id: projectId,
            tracker_id: 1,
            status_id: 1,
            priority_id: 2,
            subject: `📌 Sticky Note: ${args.title}`,
            description: args.content || ""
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
    }

    /* -----------------------------
       UPDATE ISSUE STATUS
    ----------------------------- */

    if (tool === "update_issue_status") {

      await axios.put(
        `${REDMINE_URL}/issues/${args.issue_id}.json?key=${API_KEY}`,
        { issue: { status_id: args.status_id } },
        { httpsAgent }
      );

      return {
        content: [{ type: "text", text: "Issue status updated" }]
      };
    }

    /* -----------------------------
       ADD COMMENT
    ----------------------------- */

    if (tool === "add_issue_comment") {

      await axios.put(
        `${REDMINE_URL}/issues/${args.issue_id}.json?key=${API_KEY}`,
        { issue: { notes: args.comment } },
        { httpsAgent }
      );

      return {
        content: [{ type: "text", text: "Comment added successfully" }]
      };
    }

    /* -----------------------------
       GET TIME ENTRIES
    ----------------------------- */

    if (tool === "get_time_entries") {

      const limit = args.limit || 100;
      const offset = args.offset || 0;

      let url = `${REDMINE_URL}/time_entries.json?`;

      if (args.user_id)
        url += `user_id=${args.user_id}&`;

      if (args.project_id) {
        const projectId = await resolveProjectId(args.project_id);
        url += `project_id=${projectId}&`;
      }

      if (args.from_date)
        url += `from=${args.from_date}&`;

      if (args.to_date)
        url += `to=${args.to_date}&`;

      url += `limit=${limit}&offset=${offset}&key=${API_KEY}`;

      const response = await axios.get(url, { httpsAgent });

      return {
        content: [{
          type: "text",
          text: JSON.stringify(response.data, null, 2)
        }]
      };
    }

    /* -----------------------------
       GET PROJECT MEMBERS
    ----------------------------- */

    if (tool === "get_project_members") {

      const projectId = await resolveProjectId(args.project_id);

      const response = await axios.get(
        `${REDMINE_URL}/projects/${projectId}/memberships.json?key=${API_KEY}`,
        { httpsAgent }
      );

      return {
        content: [{
          type: "text",
          text: JSON.stringify(response.data.memberships, null, 2)
        }]
      };
    }

  } catch (error) {

    return {
      content: [{
        type: "text",
        text: JSON.stringify(error.response?.data || error.message, null, 2)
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
