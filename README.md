# Multi-Agent Swarm for Retrieval-Augmented Question Answering
This project implements a multi-agent swarm architecture designed for complex question answering over very long and intricate documents. It addresses the limitations of standard RAG models by employing a collaborative, multi-stage retrieval and reasoning process to handle multi-hop queries and reduce latency.

## Approach to Solution
The system's architecture is built on three core pillars: an intelligent data ingestion pipeline, a specialized agent swarm, and a graph-based orchestration framework.

### Data Ingestion (Docstore):
The process begins by creating a low-resolution map of the document. It parses the table of contents or document metadata to establish a hierarchy. Each section is summarized and stored in a Headings Vectorstore. This allows for a fast, initial search to identify relevant sections without parsing the entire document.

### The Agent Swarm:
A team of specialized agents collaborates to answer a query.

#### `InfoAgent`:
Performs a two-stage retrieval. First, it queries the Headings Vectorstore to find relevant sections. It then performs a high-resolution parsing of only those sections to create a temporary, focused query_docs vector store for precise information extraction. An Evaluator assesses the retrieval quality before handing off the results.

#### `PlanReasonAgent`:
Acts as the strategist, breaking down complex queries into smaller, sequential steps and creating a logical plan. It rewrites queries and directs the workflow between other agents.

#### `MathCodingAgent`:
The technical executor that generates and runs Python code in a sandboxed environment to perform calculations or data manipulation based on the retrieved information.

#### `SummarizerAgent`:
The final agent that synthesizes all retrieved documents, logs, and generated data into a coherent, human-readable answer.

### System Orchestration (LangGraph):
The entire workflow is managed as a stateful graph. Agents operate as nodes and use a `handoff_tool` to pass control and information to the next agent in the sequence. State variables (`chat_history`, `agent_logs`, `retrieved_docs`, etc.) are maintained throughout the process, providing a shared memory and enabling complex, multi-step reasoning. Short-term memory is managed via `chat_history`, while a `page_cache` provides long-term memory by storing high-resolution parsed sections.

## Usage Instructions
To use the system, first initialize the Docstore with the path to your document and create the initial headings store. Then, invoke the main graph (parentgraph) with the user query.

The process is managed through a state dictionary that is passed to the graph's invoke method.

#### 1. Initialize the document store
```python
docstore = Docstore("report.pdf")
docstore.create_headings_store()
```
#### 2. Define the user query
```python
query = "Make a bar chart comparing bleu scores of state of the art models and transformer on english to german newstest"
```
#### 3. Invoke the agent swarm graph
The state dictionary contains all necessary variables for the run.
The docstore is passed via the config.
```python
res = parentgraph.invoke(
    {
        "original_user_query": query,
        "chat_history": [],
        "agent_logs": [],
        "current_agent": {},
        "plan": [],
        "retrieved_docs": []
    },
    config=
    {
        "configurable": {
            "docstore": docstore
        }
    }
)
```

#### 4. Review the agent logs for transparency
```python
print("--- Agent Logs ---")
for c in res["agent_logs"]:
    print("-----------------------")
    print(f"Agent: {c['name']}")
    print(f"Message: {c['message']}")
```

#### 5. Get the final answer
```python
print("\n--- Final Answer ---")
print(res["final_answer"])
```