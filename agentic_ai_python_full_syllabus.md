## Complete Course Syllabus — Python with Agentic AI

### Part 1 — Python Foundations

### Module 1 — Python Introduction & Setup

* Python overview and use cases
* Python installation
* Python interpreter
* Running Python scripts
* VS Code / Jupyter setup
* `pip`
* Virtual environments
* Basic project setup

### Module 2 — Python Basics

* Python syntax
* Indentation
* Comments
* Variables
* Variable naming rules
* Multiple assignment
* Input and output
* Data types
* `int`, `float`, `str`, `bool`, `None`
* Type checking
* Type casting
* Arithmetic operators
* Assignment operators
* Comparison operators
* Logical operators
* Membership operators
* Identity operators
* Operator precedence

### Module 3 — Strings

* Creating strings
* Multiline strings
* String indexing
* String slicing
* Negative indexing
* String concatenation
* String formatting
* f-strings
* Escape characters
* String methods
* `split()`
* `join()`
* `strip()`
* `replace()`
* `find()`
* `startswith()`
* `endswith()`

### Module 4 — Python Collections

* Lists
* Tuples
* Sets
* Dictionaries
* Accessing elements
* Adding and removing elements
* Updating collections
* Sorting
* Copying
* Joining collections
* Nested collections
* List of dictionaries
* Dictionary of lists
* Dictionary of dictionaries
* Collection methods
* List comprehensions
* Dictionary comprehensions
* Set comprehensions

### Module 5 — Conditional Statements & Loops

* `if`
* `elif`
* `else`
* Nested conditions
* Short-hand conditions
* `match`
* `for` loops
* `while` loops
* `range()`
* Nested loops
* `break`
* `continue`
* `pass`
* Loop `else`

### Module 6 — Functions & Scope

* Creating functions
* Calling functions
* Parameters and arguments
* Positional arguments
* Keyword arguments
* Default arguments
* Return values
* Multiple return values
* `*args`
* `**kwargs`
* Positional-only arguments
* Keyword-only arguments
* Lambda functions
* Local scope
* Global scope
* `global`
* `nonlocal`

### Module 7 — Built-in Functions & Functional Programming

* `len()`
* `type()`
* `isinstance()`
* `range()`
* `enumerate()`
* `zip()`
* `sorted()`
* `min()`
* `max()`
* `sum()`
* `any()`
* `all()`
* `map()`
* `filter()`
* `getattr()`
* `hasattr()`

### Module 8 — Modules, Packages & Dependency Management

* Creating modules
* Importing modules
* `import`
* `from ... import`
* Import aliases
* Built-in modules
* Creating packages
* `__init__.py`
* `pip`
* PyPI
* `requirements.txt`
* Virtual environments
* Dependency management

### Module 9 — File, JSON & Data Handling

* File handling
* File modes
* Reading files
* Writing files
* Appending files
* `with` statement
* File paths
* JSON basics
* Python dictionary vs JSON
* `json.loads()`
* `json.dumps()`
* Reading JSON files
* Writing JSON files
* Nested JSON
* Processing JSON responses

### Module 10 — Exception Handling & Logging

* Errors and exceptions
* `try`
* `except`
* `else`
* `finally`
* Multiple exceptions
* `raise`
* Custom exceptions
* Python logging
* Logging levels
* Log formatting
* Logging exceptions

### Module 11 — Object-Oriented Programming

* Classes
* Objects
* Attributes
* Methods
* `self`
* `__init__()`
* Instance variables
* Class variables
* Inheritance
* `super()`
* Method overriding
* Polymorphism
* Encapsulation
* Abstraction basics
* Special methods basics

### Module 12 — Iterators, Generators & Decorators

* Iterable vs iterator
* `iter()`
* `next()`
* Custom iterators
* `StopIteration`
* Generator functions
* `yield`
* Generator expressions
* Functions as objects
* Passing functions as arguments
* Nested functions
* Decorators
* Wrapper functions
* `@decorator`

### Module 13 — Regular Expressions & Utility Modules

* `re` module
* `search()`
* `findall()`
* `split()`
* `sub()`
* Text extraction
* Text cleaning
* `datetime`
* `math`
* `os`
* `pathlib`
* `sys`

### Module 14 — HTTP APIs & External Services

* HTTP basics
* REST APIs
* GET requests
* POST requests
* PUT and DELETE basics
* `requests` library
* Headers
* Query parameters
* Request body
* JSON payloads
* Status codes
* Authentication basics
* API keys
* Timeouts
* API exception handling

### Module 15 — Environment Variables, Type Hints & Data Validation

* Environment variables
* `.env`
* `python-dotenv`
* API key management
* Configuration management
* Type hints
* `Optional`
* `Any`
* `Union`
* `dataclass`
* Pydantic basics
* `BaseModel`
* Data validation
* Structured schemas

### Module 16 — Async Python & Project Structure

* Synchronous vs asynchronous programming
* `async`
* `await`
* `asyncio`
* Async functions
* Concurrent tasks
* Async API calls
* Python project organization
* `main.py`
* `config`
* `utils`
* `services`
* `tools`
* Naming conventions
* PEP 8 basics
* Basic debugging

---

# Part 2 — Generative AI Foundations

### Module 17 — Generative AI & LLM Fundamentals

* Generative AI overview
* Large Language Models
* Tokens
* Context windows
* Prompts and responses
* System, user, and assistant messages
* Model parameters
* Temperature
* Hallucinations
* LLM limitations
* Structured outputs
* Embeddings introduction
* Vector database introduction

### Module 18 — LLM API Integration with Python

* LLM SDK setup
* API credentials
* Calling LLMs from Python
* Sending messages
* Handling responses
* Conversation history
* Model configuration
* Streaming responses
* Async LLM calls
* Error handling
* Rate limits
* Retry handling

### Module 19 — Prompt Engineering

* System prompts
* User prompts
* Prompt templates
* Role prompting
* Few-shot prompting
* Context injection
* Task decomposition
* ReAct prompting
* Structured prompting
* JSON output
* Prompt validation
* Prompt guardrails

### Module 20 — Structured Outputs with Pydantic

* Structured LLM responses
* JSON schemas
* Pydantic models
* Typed outputs
* Nested schemas
* Enums
* Response validation
* Retry on invalid output
* Extracting structured information
* Structured decision making

---

# Part 3 — Agentic AI Core

### Module 21 — Tool Calling & Function Calling

* What are tools?
* Python functions as tools
* Tool schemas
* Function parameters
* Registering tools
* Tool selection by LLM
* Tool arguments
* Executing tools
* Tool results
* Multiple tools
* Parallel tool calling
* Tool validation
* Tool error handling
* Building custom tools

### Module 22 — Agentic AI Fundamentals

* What is an AI agent?
* Agent vs chatbot
* Agent architecture
* LLM
* Tools
* Memory
* State
* Planning
* Reasoning
* Actions
* Observations
* Agent loop
* Goal-based agents
* Autonomous agents
* Controlled agents
* Single-agent systems

### Module 23 — Building an Agent from Scratch in Python

* Agent state
* Conversation state
* Agent loop
* Tool selection
* Tool execution
* Observation handling
* Reasoning and action cycle
* Final response generation
* Iteration limits
* Retry mechanisms
* Error handling
* Stopping conditions
* Custom agent implementation without frameworks

### Module 24 — Agent Memory & State

* Stateless vs stateful agents
* Short-term memory
* Conversation memory
* Working memory
* Long-term memory
* User memory
* State management
* File-based memory
* Database-backed memory
* Semantic memory
* Memory retrieval
* Memory summarization
* Memory persistence

---

# Part 4 — RAG & Knowledge-Based Agents

### Module 25 — Embeddings & Vector Search

* Embeddings
* Text embeddings
* Generating embeddings with Python
* Vector representations
* Similarity search
* Cosine similarity
* Document chunking
* Metadata
* Vector stores
* Storing embeddings
* Semantic search
* Retrieving relevant documents

### Module 26 — Retrieval-Augmented Generation

* RAG architecture
* Document loading
* Text splitting
* Chunking strategies
* Embedding documents
* Vector database integration
* Retrieval
* Context augmentation
* Prompt construction
* Response generation
* Source attribution
* RAG limitations
* Building a RAG application in Python

### Module 27 — Agentic RAG

* Traditional RAG vs Agentic RAG
* Agent-controlled retrieval
* Query rewriting
* Multi-query retrieval
* Dynamic query generation
* Retrieval tools
* Relevance checking
* Self-correcting retrieval
* Web + vector search
* Database + document retrieval
* Building an Agentic RAG workflow

---

# Part 5 — Agent Frameworks

### Module 28 — LangChain Fundamentals

* LangChain architecture
* Models
* Prompts
* Prompt templates
* Output parsers
* Runnables
* Chains
* Tools
* Retrievers
* Documents
* Memory concepts
* LCEL basics
* Custom Python integrations

### Module 29 — Building Agents with LangChain

* LangChain agents
* Tool decorators
* Custom tools
* Agent prompts
* Tool-calling agents
* ReAct agents
* Agent executors
* Intermediate steps
* Error handling
* End-to-end agent creation

### Module 30 — LangGraph Fundamentals

* LangGraph overview
* Graph-based agents
* State
* Nodes
* Edges
* START and END
* Conditional edges
* State transitions
* Typed state
* Graph compilation
* Graph execution
* Cyclic workflows

### Module 31 — Stateful Agents with LangGraph

* Message state
* Tool nodes
* Conditional routing
* Agent loops
* Checkpointing
* Persistence
* Conversation threads
* Retry logic
* Human intervention
* Pause and resume
* Building complete LangGraph workflows

---

# Part 6 — Advanced Agentic AI

### Module 32 — Planning, Reasoning & Self-Correction

* ReAct agents
* Planner-executor architecture
* Task decomposition
* Plan-and-execute
* Router agents
* Reflection
* Critic agents
* Self-correction
* Retry and refinement
* Goal tracking
* Dynamic planning
* Execution monitoring

### Module 33 — Multi-Agent Systems

* Single-agent vs multi-agent
* Specialized agents
* Supervisor agents
* Worker agents
* Router pattern
* Hierarchical agents
* Task delegation
* Agent communication
* Shared state
* Sequential workflows
* Parallel workflows
* Collaborative agents

### Module 34 — Human-in-the-Loop Agents

* Human approval
* Approval before tool execution
* Agent checkpoints
* Pause and resume
* Human validation
* Editing agent state
* Escalation workflows
* Human feedback loops

### Module 35 — External Tools, SQL & Research Agents

* REST API tools
* Web search tools
* File tools
* Calculator tools
* Database tools
* SQL agents
* Natural language to SQL
* Query generation
* Query validation
* Read-only database agents
* Web research agents
* Search planning
* Multi-source research
* Summarization
* Citation handling

### Module 36 — MCP & Agent Interoperability

* Model Context Protocol fundamentals
* MCP architecture
* MCP client
* MCP server
* MCP tools
* MCP resources
* MCP prompts
* Exposing Python functions through MCP
* Connecting agents to MCP servers
* Agent-to-Agent concepts
* Agent discovery
* Agent capabilities
* Task delegation
* Agent interoperability

---

# Part 7 — Production-Ready Agentic AI

### Module 37 — Guardrails, Security & Reliability

* Input validation
* Output validation
* Prompt injection
* Tool misuse
* Sensitive data handling
* Permission boundaries
* Tool allowlists
* Human approval
* Iteration limits
* Timeouts
* Retry policies
* Fallback models
* Safe agent design

### Module 38 — Observability & Evaluation

* Agent logging
* Tracing
* Agent execution traces
* Tool-call monitoring
* Token usage
* Latency
* Cost tracking
* Prompt evaluation
* Response evaluation
* Tool selection accuracy
* RAG evaluation
* Agent success metrics
* Debugging agent workflows

### Module 39 — Productionizing Agentic AI Applications

* Production project structure
* FastAPI integration
* REST endpoints
* Async execution
* Configuration management
* Secrets management
* Authentication
* Session management
* Rate limiting
* Caching
* Docker basics
* Deployment concepts
* Scaling agents
* Cost optimization

---

# Module 40 — Final Capstone Project

### Multi-Agent Enterprise AI Assistant

* Python backend
* LLM API integration
* Prompt templates
* Structured outputs
* Pydantic models
* Python tools
* Tool/function calling
* Agent state
* Conversation memory
* Document ingestion
* Embeddings
* Vector database
* RAG
* Agentic RAG
* Web search
* SQL/database tool
* Router agent
* Research agent
* Data agent
* Supervisor agent
* Multi-agent orchestration
* LangGraph workflow
* Human approval
* MCP integration
* Guardrails
* Retry and fallback mechanisms
* Logging and tracing
* FastAPI endpoint
* Docker deployment
* Production-ready project structure

### Overall Learning Flow

**Python Fundamentals → APIs & Async Python → GenAI & LLMs → Prompt Engineering → Structured Outputs → Tool Calling → Agents → Memory → RAG → Agentic RAG → LangChain → LangGraph → Planning → Multi-Agent Systems → MCP → Guardrails → Evaluation → Deployment → Capstone Project**
