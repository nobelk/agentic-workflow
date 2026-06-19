# Agentic-workflow

## History

- Early integrations of LLMs focused on simple, stateless prompt-response interfaces
- Production systems now reuire autonomous execution flow to achieve complex goals

## Agent

- A traditional app that uses a language model as a dynamic routing and decision-making component.
- Building reliable agents require: state management, input validation, structured database queries, and error handling
- An agent may use a tool call flow to check the status of an order:
  ![Agent flow](img/chatbot-vs-agent-flow-control.png)

```Python
import json
client = AsyncOpenAI()

# 1. A chatbot only generates text responses based on context inputs.
async def run_chatbot(user_message):
    resp = await client.chat.completions.create(
        model="gpt-5.4-nano",
        messages=[{"role": "user", "content": user_message}]
    )
    return resp.choices[0].message.content

# 2. Local tool implementation
def get_shipping_date(order_id):
    if order_id == 982:
        return "May 30th via FedEx (tracking: FX-99281)"
    return "Order not found"

# 3. An agent uses tools to fetch data and generate a final response.
async def run_agent(user_message):
    tools = [{
        "type": "function",
        "function": {
            "name": "get_shipping_date",
            "description": "Get the shipping date for a given order ID.",
            "parameters": {
                "type": "object",
                "properties": {
                    "order_id": {"type": "integer", "description": "The order ID to lookup"}
                },
                "required": ["order_id"]
            }
        }
    }]

    messages = [{"role": "user", "content": user_message}]

    # Turn 1: Model decides to call the tool
    resp = await client.chat.completions.create(
        model="gpt-5.4-nano",
        messages=messages,
        tools=tools
    )
    msg = resp.choices[0].message
    messages.append(msg)

    if msg.tool_calls:
        call = msg.tool_calls[0]
        tool_name = call.function.name
        args = json.loads(call.function.arguments)

        print(f"  [AGENT SYSTEM] Model requested: {tool_name}(order_id={args.get('order_id')})")

        # Run the local python tool
        if tool_name == "get_shipping_date":
            outcome = get_shipping_date(args.get("order_id"))
        else:
            outcome = "Unknown tool"

        print(f"  [AGENT SYSTEM] Tool result: {outcome}")

        # Feed the outcome back as a tool message
        messages.append({
            "role": "tool",
            "tool_call_id": call.id,
            "content": outcome
        })

        # Turn 2: Model reads the tool output to construct its final reply
        resp2 = await client.chat.completions.create(
            model="gpt-5.4-nano",
            messages=messages
        )
        return resp2.choices[0].message.content

    return msg.content

# Execute both models with a query that requires database access
query = "When will order 982 ship?"
print(f"User Query: '{query}'\n")

# Chatbot Execution
chatbot_reply = await run_chatbot(query)
print(f"--- Chatbot Output ---")
print(chatbot_reply)
print()

# Agent Execution
agent_reply = await run_agent(query)
print(f"--- Agent Output ---")
print(agent_reply)

```

# The Fixedness Spectrum: Workflows, Routers, and Agents

> Autonomy is a continuum called Fixedness Spectrum

Workflows           --> Routers           --> Agents
=====================================================
100% Predictable    Highly Predictable    Variable Predictability
Low Latency         Low Latency           High Latency
Low cost            Moderate cost         High cost


## Workflows
The application execution path is fixed. The language model is restricted to parsing inputs (e.g., extracting fields from a document) or generating text at predefined stages.

![Workflow](./img/workflow-pattern.png)

## Routers (Conditional Routing)
A router pattern uses a classification component (often a small, fast language model or a heuristic rule engine) to inspect incoming text and route the request to a pre-defined, deterministic workflow.

![Router](./img/router-pattern.png)

## Agents
An agent is given a set of tool descriptions (functions) and an open-ended goal. The language model determines the sequence of tool executions dynamically. At each turn, it reviews previous outputs to decide the next step, terminating only when its goal is achieved.

![Agents](./img/agent-pattern.png)


# The Principle of Parsimony
> Use the least autonomous pattern that satisfies the system requirements.


# The Core Loop
## State Accumulation Execution Loop
Agents are implemented using standard loops and conditional branching.

## Execution pattern follows four distinct phases:
- Observe: Read initial request and the _accumulated_ historical context
- Decide: Query the language model with the context.  Model returns an answer or a structured request execute a tool
- Act: If a tool call is requested, parse arguments, run the function and capture the output
- Record: Append the model's request and the results back into the conversation history, and return to step 1.

# Turn Constraints and Termination Guards
> Agents may get into infinite execution logs since the execution cycle depend on nondeterministic outputs

> A hard termination guard is mandatory in production, e.g., 5-10 turns before forcing programmatic escalation or termination

# Bare-Metal Execution Loop
![Execution trace](img/execution-trace.png)

```Python

import json, sqlite3
client = AsyncOpenAI()

# 1. Initialize an in-memory database representing commercial order state
db = sqlite3.connect(":memory:")
db.executescript(
    "CREATE TABLE orders(id INT, status TEXT, date TEXT, carrier TEXT);"
    "INSERT INTO orders VALUES (982, 'Shipped', 'May 28', 'FedEx');"
    "INSERT INTO orders VALUES (104, 'Processing', 'Pending', 'None');"
)

# 2. Define the local function representing a database query tool
def query_order_status(order_id):
    print(f"  [EXECUTE] Running local database lookup for Order #{order_id}...")
    cursor = db.cursor()
    cursor.execute("SELECT status, date, carrier FROM orders WHERE id = ?", (order_id,))
    row = cursor.fetchone()
    if row:
        return f"Status: {row[0]}, Date: {row[1]}, Carrier: {row[2]}"
    return "Order not found."

# 3. Register the function schema signature
tools = [{
    "type": "function",
    "function": {
        "name": "query_order_status",
        "description": "Look up the status, shipment date, and carrier of an order by its ID.",
        "parameters": {
            "type": "object",
            "properties": {
                "order_id": {"type": "integer", "description": "The order ID to check"}
            },
            "required": ["order_id"]
        }
    }
}]

# 4. Execute the agentic feedback loop
async def run_agent(question):
    print(f"--- Starting Agent Loop for input: '{question}' ---\n")
    
    messages = [
        {"role": "system", "content": "You are a customer service assistant. Use the query_order_status tool to check order statuses for customers."},
        {"role": "user", "content": question}
    ]
    
    max_turns = 5
    for turn in range(max_turns):
        print(f"[TURN {turn + 1}] Querying model...")
        resp = await client.chat.completions.create(
            model="gpt-5.4-nano",
            messages=messages,
            tools=tools
        )
        msg = resp.choices[0].message
        messages.append(msg)
        
        # Terminate if the model decides to respond directly to the user
        if not msg.tool_calls:
            print(f"[TURN {turn + 1}] Model responded directly.")
            break
            
        # Parse and execute requested tool calls
        for call in msg.tool_calls:
            tool_name = call.function.name
            tool_args = json.loads(call.function.arguments)
            print(f"[TURN {turn + 1}] Model requested tool: {tool_name} with args: {tool_args}")
            
            if tool_name == "query_order_status":
                result = query_order_status(tool_args["order_id"])
            else:
                result = "Unknown tool."
                
            # Append execution result back to the context
            messages.append({
                "role": "tool",
                "tool_call_id": call.id,
                "content": result
            })
            print(f"[TURN {turn + 1}] Tool result recorded. Continuing loop...\n")
            
    return messages

# Execute the agent loop with a sample customer query
pretty_print_run(await run_agent("Where is my order 982?"))

```
# Structural Decoupling

## Decoupling Reasoning and Action
The language model only emits a string requesting an action. It has no mechanism to execute the database query itself. The actual database execution happens strictly within the application environment. This preserves control boundaries.

## State Accumulation 
The outcomes of function executions must be appended to the conversation history message list before the next turn starts. This history is what provides the stateless model with short-term context memory.

# The Tool-Calling Interface
## Context Boundaries and Statelessness

Reasoning -------> |
      ^            |
      |            v         
      |         Action
       <-----------|

### Reasoning (Stateless): 
The model reads the conversation history and a description of available tools (schemas). It decides which action to take next and returns a structured instruction.

### Action (Stateful): 
The application hosting the model parses this structured instruction, executes the corresponding code in its local environment, and returns the result back to the model.

> The boundary between these two systems is defined by the tool-calling schema.

## Schema Definition and Parameter Expose
- To enable tool selection, the application must pass a list of schema signatures to the completions API. 
- These schemas define the name, purpose, and required parameters of each function using JSON Schema formatting. 
- The model uses these definitions to format its output arguments.

# The Execution Cycle
![Execution Cycle](img/execution-cycle.png)

## Request Generation: 
The model evaluates the user query against the tool schemas. If it requires external data, it suspends text generation and outputs a structured `tool_calls` request containing the function name and a JSON-encoded string of arguments.

## Native Execution: 
The hosting application intercepts the response, parses the arguments, executes the native function, and captures the return value as a string.

## Context Resumption: 
The application appends the tool results to the conversation history as a new message with the role tool and queries the completions API again. The model consumes this updated history to produce the final answer.

## Tool Schema Matching Example

```Python

import json
client = AsyncOpenAI()

# 1. Native Python implementation of the tool
def calculate_loan_payment(principal, rate, years):
    print(f"  [EXECUTE] Running calculate_loan_payment with P={principal}, R={rate}, Y={years}")
    monthly_rate = rate / 12.0
    months = years * 12
    if monthly_rate == 0:
        payment = principal / months
    else:
        payment = principal * (monthly_rate * (1 + monthly_rate)**months) / ((1 + monthly_rate)**months - 1)
    return f"Monthly Payment: ${payment:.2f}"

# 2. Schema definition matching the function parameters
tools = [{
    "type": "function",
    "function": {
        "name": "calculate_loan_payment",
        "description": "Calculate the monthly amortization payment for a loan with interest.",
        "parameters": {
            "type": "object",
            "properties": {
                "principal": {"type": "number", "description": "The total principal loan amount"},
                "rate": {"type": "number", "description": "The annual interest rate (e.g. 0.055 for 5.5%)"},
                "years": {"type": "integer", "description": "The loan duration term in years"}
            },
            "required": ["principal", "rate", "years"]
        }
    }
}]

# 3. Agent execution loop
async def run_calculator_agent(query):
    messages = [
        {"role": "system", "content": "You are a financial calculation assistant. Use the calculate_loan_payment tool to answer inquiries."},
        {"role": "user", "content": query}
    ]
    
    # Query model with the tools registered
    resp = await client.chat.completions.create(
        model="gpt-5.4-nano",
        messages=messages,
        tools=tools
    )
    msg = resp.choices[0].message
    messages.append(msg)
    
    if msg.tool_calls:
        call = msg.tool_calls[0]
        tool_name = call.function.name
        args = json.loads(call.function.arguments)
        
        # Run the local python tool
        if tool_name == "calculate_loan_payment":
            outcome = calculate_loan_payment(
                principal=args.get("principal"),
                rate=args.get("rate"),
                years=args.get("years")
            )
        else:
            outcome = "Error: Unknown tool name."
            
        # Feed the outcome back to the context
        messages.append({
            "role": "tool",
            "tool_call_id": call.id,
            "content": outcome
        })
        
        # Turn 2: Generate final response
        resp2 = await client.chat.completions.create(
            model="gpt-5.4-nano",
            messages=messages
        )
        messages.append(resp2.choices[0].message)
        
    return messages

query = "Compute my monthly payment for a loan of $15000 at 5.5% annual interest over 4 years."
pretty_print_run(await run_calculator_agent(query))

```

# Structured Retrieval: Database Queries (SQL)
## Rational Retrieval and Text-to-SQL
- Databases require precise queries written in Structured Query Language (SQL).
- The language model is used as a Text-to-SQL generator: 
  - it translates natural language requests into SQL statements, 
  - executes them via a tool
  - reads the returned data to answer the user
    To perform this translation, the model must understand the schema of the database. This is achieved by including metadata in the model's prompt instructions:
- Table DDL: The SQL statements used to create the tables (e.g., CREATE TABLE customers ...).
  - Column Descriptions: Explanations of specific fields, units, and relationships.
  - Sample Queries: Example inputs and their corresponding SQL outputs to establish formatting expectations.


## Read/Write Security Boundary
- Exposing a database connection to an autonomous model introduces substantial security risks. 
- While SQL is a powerful query language, it is not inherently read-only; it contains commands to write, modify, and delete data (INSERT, UPDATE, DELETE, DROP). 
- Exposing an unrestricted database connection allows for potential SQL injection attacks or model hallucinations that can destroy data or compromise privacy.

> Developers must never rely on prompt instructions (e.g., "only write SELECT queries") to secure a database. 

The database connection profile used by the agent tool must be `programmatically restricted` to *read-only* access (such as SELECT permissions on a specific read-replica or restricted user account). Any attempt to write or alter the schema must trigger a database permission exception.

![Relational Retrieval](img/relational-retrieval.png)

- Generation: The model parses the schema definition and compiles the user's natural language request into a SELECT statement.
- Privilege Enforcement: The execution environment executes the query using a connection profile that rejects non-SELECT queries.
- Result Formatting: The matching rows are converted to a structured format (like a JSON array) and appended to the context.

### Example

```Python

import json, sqlite3
client = AsyncOpenAI()

# 1. Initialize database with customer records
db = sqlite3.connect(":memory:")
db.executescript(
    "CREATE TABLE customers (id INT, name TEXT, balance REAL, country TEXT);"
    "INSERT INTO customers VALUES (1, 'Alice Smith', 1250.50, 'US');"
    "INSERT INTO customers VALUES (2, 'Bob Jones', 8200.00, 'CA');"
    "INSERT INTO customers VALUES (3, 'Charlie Brown', 450.00, 'US');"
    "INSERT INTO customers VALUES (4, 'Diana Prince', 15000.00, 'UK');"
)

# 2. Expose a database query tool with security validation
def run_readonly_query(sql_query):
    print(f"  [EXECUTE] Running SQL query on database...")
    clean_query = sql_query.strip().upper()
    
    if not clean_query.startswith("SELECT"):
        raise PermissionError("Database Error: Write privileges denied. Connection is read-only.")
    if ";" in clean_query and clean_query.count("SELECT") < clean_query.count(";"):
        raise PermissionError("Database Error: Multiple queries blocked. Only single SELECT statements allowed.")
    
    cursor = db.cursor()
    cursor.execute(sql_query)
    columns = [desc[0] for desc in cursor.description]
    rows = cursor.fetchall()
    results = [dict(zip(columns, row)) for row in rows]
    return json.dumps(results)

# 3. Register the tool schema signature
tools = [{
    "type": "function",
    "function": {
        "name": "run_readonly_query",
        "description": "Execute a raw SQL query on the database. The connection profile is read-only and only SELECT statements are permitted.",
        "parameters": {
            "type": "object",
            "properties": {
                "sql_query": {
                    "type": "string", 
                    "description": "The exact SQL SELECT statement to run. Columns: id (int), name (text), balance (real), country (text)."
                }
            },
            "required": ["sql_query"]
        }
    }
}]

# 4. Agent loop
async def run_sql_agent(question):
    messages = [
        {
            "role": "system", 
            "content": "You are a database access assistant. Translate user questions to SQL queries and use run_readonly_query to run them. Table schema: customers(id, name, balance, country)."
        },
        {"role": "user", "content": question}
    ]
    
    resp = await client.chat.completions.create(
        model="gpt-5.4-nano",
        messages=messages,
        tools=tools
    )
    msg = resp.choices[0].message
    messages.append(msg)
    
    if msg.tool_calls:
        call = msg.tool_calls[0]
        tool_name = call.function.name
        args = json.loads(call.function.arguments)
        
        if tool_name == "run_readonly_query":
            try:
                outcome = run_readonly_query(args.get("sql_query"))
            except Exception as e:
                outcome = f"Exception: {str(e)}"
        else:
            outcome = "Error: Unknown tool."
            
        messages.append({
            "role": "tool",
            "tool_call_id": call.id,
            "content": outcome
        })
        
        resp2 = await client.chat.completions.create(
            model="gpt-5.4-nano",
            messages=messages
        )
        messages.append(resp2.choices[0].message)
        
    return messages

query = "Who is our highest-balance customer in the US, and what is their balance?"
pretty_print_run(await run_sql_agent(query))


```