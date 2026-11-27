# MCP-Based AI Research Assistant

## 1. Project Overview

### Objective

The **MCP-Based AI Research Assistant** is a small, working prototype
that demonstrates how a Python application can use the Model Context
Protocol (MCP) to connect to a tool and pass the tool's results to an AI
model.

The application accepts a research question, calls an MCP tool named
`web_search`, receives research data from the MCP server, and sends that
data to OpenAI. OpenAI then generates a clear, beginner-friendly
summary.

### Current project status

This is a **working MVP (Minimum Viable Product)**. The MCP integration
and OpenAI summarization workflow are working. However, the current
`web_search` tool returns predefined demonstration data. It does **not**
perform a live internet search because the Tavily search service was
unavailable within the project's current account limits.

------------------------------------------------------------------------

## 2. Technologies Used

  -----------------------------------------------------------------------
  Technology                          Purpose in this project
  ----------------------------------- -----------------------------------
  Python                              Coordinates the steps and connects
                                      the components

  Model Context Protocol (MCP)        Provides a standard way for the
                                      application to communicate with
                                      tools

  FastMCP                             Simplifies the creation of the MCP
                                      server and its tools

  MCP Client                          Connects to the MCP server,
                                      discovers tools, and invokes them

  OpenAI API (`gpt-4o-mini`)          Generates a research summary from
                                      the supplied information

  Requests                            Used in the earlier Tavily
                                      integration to send an HTTP request

  Google Colab                        Provides the notebook environment
                                      used to build and test the
                                      prototype

  Tavily (planned integration)        Intended to provide live web-search
                                      results; not active in the current
                                      demo workflow
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 3. High-Level Architecture

The project has four main parts:

1.  **User:** Enters a research question.
2.  **Python application:** Coordinates the workflow and decides which
    MCP tool to call.
3.  **MCP client and MCP server:** The client connects to the server and
    invokes the `web_search` tool. The server runs the tool and returns
    its results.
4.  **OpenAI:** Receives the returned research data and produces a
    readable summary.

### Workflow diagram

``` text
User enters a research question
              |
              v
      Python application
       (orchestrates flow)
              |
              v
         MCP Client
              |
       Calls web_search
              |
              v
         MCP Server
       Executes the tool
              |
              v
    Returns sample research data
              |
              v
      Python application
       passes data to OpenAI
              |
              v
        OpenAI API
      generates summary
              |
              v
     Research summary shown
          to the user
```

**Important:** In the current implementation, Python explicitly calls
`web_search`. OpenAI does not independently decide which tool to use or
invoke it. The application is therefore an MCP-based tool integration
prototype, not a fully autonomous agent.

------------------------------------------------------------------------

## 4. Understanding the Main Components

### 4.1 Python

Python acts as the glue between the components. It:

-   creates the MCP server and tool;
-   creates an MCP client connection;
-   asks the client to invoke `web_search`;
-   extracts the returned data;
-   sends the data and the user's question to OpenAI; and
-   displays the generated summary.

### 4.2 Model Context Protocol (MCP)

MCP is a standard communication protocol that allows an AI application
to connect to tools and data sources.

In this project, MCP provides the communication path between the Python
application (through its MCP client) and the MCP server that exposes
`web_search`.

MCP does not automatically decide which tool should be used. The
application must provide that decision-making logic. Here, the Python
code explicitly requests the `web_search` tool.

### 4.3 FastMCP

FastMCP is a Python library that makes it easier to build MCP servers
and clients.

The server is created with:

``` python
from fastmcp import FastMCP

mcp = FastMCP("Research Assistant Server")
```

-   `FastMCP` is used to create an MCP server.
-   `mcp` is the server instance.
-   The server instance is used to register tools.

### 4.4 MCP tool: `web_search`

The tool is defined as a Python function and registered with the MCP
server:

``` python
@mcp.tool
def web_search(query: str):
    """Returns demonstration research results for a given query."""

    results = [
        {
            "title": "Introduction to Agentic AI",
            "content": "Agentic AI systems can plan tasks, use tools, and take actions to achieve goals.",
            "source": "Demonstration sample"
        },
        {
            "title": "How AI Agents Use Tools",
            "content": "AI agents can connect to external tools and services to retrieve information and complete tasks.",
            "source": "Demonstration sample"
        },
        {
            "title": "Understanding the Model Context Protocol",
            "content": "MCP provides a standard way for AI applications to communicate with external tools and data sources.",
            "source": "Demonstration sample"
        }
    ]

    return results
```

**What does `@mcp.tool` do?**

The `@mcp.tool` decorator registers the function with the MCP server and
makes it available as an MCP tool. Without the decorator, `web_search`
would simply be a regular Python function and would not be exposed
through the MCP server's tool interface.

**Current limitation:** The function accepts a `query` argument, but the
current demonstration version does not use it to search or filter the
sample results. It returns the predefined results each time.

### 4.5 MCP client

The MCP client connects to the server, discovers the available tools,
and invokes a tool when requested.

The project uses FastMCP's client:

``` python
from fastmcp import Client

async with Client(mcp) as mcp_client:
    tools = await mcp_client.list_tools()
```

The `list_tools()` call discovers the tools exposed by the server. In
this project, the available tool is `web_search`.

The client then invokes it:

``` python
search_result = await mcp_client.call_tool(
    "web_search",
    {"query": question}
)
```

This asks the server to execute the `web_search` tool with the user's
question as its `query` argument.

### 4.6 OpenAI API

The OpenAI API receives the research question and the data returned by
the MCP tool. It generates a summary using the supplied information.

The project uses the Responses API:

``` python
response = client.responses.create(
    model="gpt-4o-mini",
    instructions=(
        "You are a research assistant. "
        "Answer using only the supplied research information. "
        "If information is insufficient, say so."
    ),
    input=f"""
    Research question: {question}

    Research information:
    {json.dumps(research_data, indent=2)}

    Prepare a clear, beginner-friendly research summary.
    """
)
```

-   `model` identifies the OpenAI model.
-   `instructions` tells the model how to respond.
-   `input` contains the user's question and the research information.
-   `response.output_text` contains the generated summary.

------------------------------------------------------------------------

## 5. How the Complete Workflow Runs

The main orchestration function is `research_assistant(question)`.

Its steps are:

1.  **Receive the question:** The function accepts the user's research
    question.
2.  **Connect to the MCP server:** The code opens an MCP client
    connection.
3.  **Invoke the tool:** The client calls `web_search` and passes the
    question.
4.  **Receive the tool result:** The MCP server runs the tool and
    returns its sample results.
5.  **Extract the result:** The code reads the text returned by the MCP
    tool and converts the JSON text into Python data.
6.  **Call OpenAI:** The Python application sends the question and
    extracted research data to the OpenAI Responses API.
7.  **Generate the summary:** OpenAI prepares a beginner-friendly answer
    based only on the supplied information.
8.  **Display the answer:** The application prints the question and
    summary.

### Why does the code use `json.loads()`?

The MCP result in this environment is returned as JSON-formatted text
inside the first text content item. The code extracts that text and
converts it into Python data:

``` python
research_data = json.loads(
    search_result.content[0].text
)
```

`json.loads()` converts JSON text into Python objects, such as lists and
dictionaries.

The code later uses `json.dumps()` to format the Python data as JSON
text before including it in the OpenAI request:

``` python
json.dumps(research_data, indent=2)
```

In short:

-   `json.loads()` --- JSON text to Python data.
-   `json.dumps()` --- Python data to JSON text.

------------------------------------------------------------------------

## 6. Asynchronous Programming: `async`, `async with`, and `await`

The MCP client operations are asynchronous, so the project uses Python's
asynchronous programming syntax.

  -----------------------------------------------------------------------
  Keyword                             Meaning in this project
  ----------------------------------- -----------------------------------
  `async def`                         Defines an asynchronous function

  `async with`                        Opens and manages an asynchronous
                                      resource, such as the MCP client
                                      connection

  `await`                             Waits for an asynchronous operation
                                      to finish before using its result
  -----------------------------------------------------------------------

For example:

``` python
async def research_assistant(question):
    async with Client(mcp) as mcp_client:
        search_result = await mcp_client.call_tool(
            "web_search",
            {"query": question}
        )
```

The `await` keyword is used because the tool call is asynchronous. It
lets the program wait for the result while allowing the event loop to
manage other asynchronous work.

In Google Colab, the function is run with:

``` python
await research_assistant(
    "How do Agentic AI systems use tools?"
)
```

------------------------------------------------------------------------

## 7. API Key and Secret Management

The OpenAI API key is stored in Google Colab Secrets rather than being
written directly into the notebook.

Example:

``` python
from google.colab import userdata
import os
from openai import OpenAI

openai_key = userdata.get("OPENAI_API_KEY").strip()
os.environ["OPENAI_API_KEY"] = openai_key

client = OpenAI(api_key=openai_key)
```

-   `userdata.get()` retrieves the secret from Colab Secrets.
-   `.strip()` removes accidental leading or trailing whitespace.
-   `os.environ` makes the key available as an environment variable.
-   `OpenAI()` initializes the API client.

**Security reminders:**

-   Never add API keys to source code, notebook cells, screenshots, or
    GitHub.
-   Do not commit notebook output that contains credentials.
-   Keep API keys in Colab Secrets or another suitable secrets manager.
-   If a key is exposed, revoke it and create a replacement.

The current sample-data workflow does not require a Tavily API key.

------------------------------------------------------------------------

## 8. Why Tavily Is Not Active in the Current Version

Tavily was initially selected as the external search provider for live
web-search results. The project attempted to send a request to Tavily's
search API.

The request returned HTTP status `432`, indicating that the account had
reached a plan limit. The decision was made not to purchase a paid plan
just for this prototype.

To complete and demonstrate the MCP-to-OpenAI workflow, the `web_search`
tool was changed to return predefined sample data.

This means:

-   the MCP server and client communication can still be demonstrated;
-   the MCP tool can still be discovered and invoked;
-   OpenAI can still summarize the data returned by the tool;
-   the current tool does not retrieve current information from the
    internet; and
-   the sample results should not be presented as live search results or
    verified research sources.

Tavily can be integrated again later if live web search is required and
an appropriate account plan is available.

------------------------------------------------------------------------

## 9. What This Project Demonstrates

The prototype demonstrates that:

-   an MCP server can expose a Python function as a tool;
-   an MCP client can connect to the server and discover available
    tools;
-   the client can invoke a tool and receive its result;
-   Python can extract and pass tool output to an AI model;
-   the OpenAI API can generate a readable summary from supplied
    information; and
-   API credentials can be loaded from a secrets store instead of
    hardcoded in the notebook.

------------------------------------------------------------------------

## 10. Current Limitations

1.  **No live web search:** `web_search` returns predefined
    demonstration results.
2.  **One tool only:** The MCP server currently exposes one tool,
    `web_search`.
3.  **No autonomous tool selection:** Python explicitly calls
    `web_search`; OpenAI does not choose and invoke tools independently.
4.  **In-memory transport:** The MCP client and server communicate using
    FastMCP's in-memory transport in the Colab environment. The server
    is not separately deployed as a remote service.
5.  **Limited result validation:** The prototype has basic handling for
    the expected sample response and is not a production-ready research
    system.
6.  **No source verification:** The demonstration results are
    illustrative content, not independently verified live sources.

------------------------------------------------------------------------

## 11. Possible Future Enhancements

The project can be extended in stages:

-   Reconnect Tavily or another search provider to retrieve live web
    results.
-   Make the search tool use the user's query to retrieve relevant
    results.
-   Return real source titles, URLs, and short content extracts.
-   Add error handling for API failures, missing results, and invalid
    responses.
-   Add more MCP tools, such as a document search or calculator tool.
-   Implement model-driven tool selection and invocation if a more
    agentic workflow is desired.
-   Deploy the MCP server separately and connect to it using a suitable
    transport.
-   Add tests and logging to improve reliability.

These are potential enhancements, not features already implemented in
the current prototype.

------------------------------------------------------------------------

## 12. Interview Explanation

### Short explanation

"I built an MCP-Based AI Research Assistant using Python, FastMCP, MCP,
and the OpenAI API. The application accepts a research question, uses an
MCP client to invoke a `web_search` tool exposed by an MCP server, and
passes the returned data to OpenAI to generate a beginner-friendly
summary. Python orchestrates the workflow, while MCP provides the
standard communication between the client and server. The current
version is a working MVP that uses demonstration search data; live
Tavily search is a planned enhancement."

### If asked, "Is this a fully autonomous AI agent?"

"No. The current version demonstrates MCP-based tool integration and AI
summarization. Python explicitly selects and invokes the `web_search`
tool. OpenAI generates the summary, but it does not independently plan
the workflow or choose tools. Model-driven tool selection and invocation
would be a future enhancement."

### If asked, "Does it perform live web searches?"

"Not in the current version. I initially integrated Tavily, but the
account returned a plan-limit error. To complete the prototype without
moving to a paid plan, I used predefined demonstration results. The
workflow can be connected to Tavily or another search provider when live
search is available."

------------------------------------------------------------------------

## 13. Final Project Summary

The MCP-Based AI Research Assistant is a working prototype that
demonstrates how Python, MCP, FastMCP, and OpenAI can work together.

Its main learning outcome is understanding the complete tool-integration
flow:

**Question → Python orchestration → MCP Client → MCP Server Tool → Tool
Result → OpenAI → Research Summary**

The project provides a foundation for future work involving live search,
multiple MCP tools, and more autonomous agent workflows.
