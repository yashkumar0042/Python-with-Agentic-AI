## Agentic AI with Python — Course Syllabus

### Module 1 — Generative AI & LLM Fundamentals

* Generative AI overview
* Large Language Models
* Tokens and context windows
* Prompts and responses
* System, user, and assistant messages
* Temperature and model parameters
* Hallucinations and limitations
* Structured outputs
* Introduction to embeddings
* Introduction to vector databases

### Module 2 — LLM API Integration with Python

* Setting up LLM SDKs
* API keys and environment variables
* Sending prompts from Python
* Chat completions
* Message history
* Model parameters
* Handling responses
* Error handling
* Rate limits
* Streaming responses
* Async LLM calls

### Module 3 — Prompt Engineering for Agents

* System prompts
* User prompts
* Prompt templates
* Role prompting
* Few-shot prompting
* Chain-of-thought concepts
* ReAct pattern
* Task decomposition
* Context injection
* Structured prompting
* JSON output
* Prompt validation
* Guardrails in prompts

### Module 4 — Structured Outputs & Pydantic

* Structured LLM responses
* JSON schemas
* Pydantic models
* Response validation
* Typed outputs
* Enum-based outputs
* Nested schemas
* Retry on invalid output
* Extracting structured information
* Using structured output for agent decisions

### Module 5 — Tool Calling / Function Calling

* What are tools?
* Python functions as tools
* Tool schemas
* Function parameters
* Registering tools
* Tool selection by LLM
* Tool arguments
* Executing tools
* Returning tool results
* Multiple tools
* Tool error handling
* Tool validation
* Parallel tool calling
* Building custom tools

### Module 6 — Agentic AI Fundamentals

* What is an AI agent?
* Agent vs chatbot
* Agent components
* LLM
* Tools
* Memory
* State
* Planning
* Reasoning
* Observation
* Actions
* Agent loop
* Goal-based agents
* Autonomous vs controlled agents
* Single-agent systems

### Module 7 — Building an Agent from Scratch in Python

* Agent state
* Conversation state
* Agent loop
* Reasoning and action cycle
* Tool selection
* Tool execution
* Observation handling
* Final response generation
* Maximum iteration limits
* Retry mechanisms
* Error handling
* Stopping conditions
* Building a custom Python agent without frameworks

### Module 8 — Agent Memory

* Stateless vs stateful agents
* Short-term memory
* Conversation memory
* Long-term memory
* Working memory
* User preferences
* Memory storage
* JSON/file-based memory
* Database-backed memory
* Semantic memory
* Memory retrieval
* Memory summarization
* Memory management strategies

### Module 9 — Embeddings & Vector Search

* What are embeddings?
* Text embeddings
* Embedding generation using Python
* Vector representations
* Similarity search
* Cosine similarity
* Chunking documents
* Metadata
* Vector stores
* Storing embeddings
* Retrieving relevant documents
* Semantic search

### Module 10 — Retrieval-Augmented Generation (RAG)

* What is RAG?
* RAG architecture
* Document loading
* Text splitting
* Chunking strategies
* Embedding documents
* Vector database integration
* Similarity search
* Retrieval
* Context augmentation
* Prompt construction
* RAG response generation
* Source attribution
* RAG limitations
* Basic RAG pipeline in Python

### Module 11 — Agentic RAG

* Traditional RAG vs Agentic RAG
* Agent-controlled retrieval
* Dynamic query generation
* Query rewriting
* Multi-query retrieval
* Tool-based retrieval
* Retrieval decision making
* Document relevance checking
* Self-correcting retrieval
* Web + vector search
* Database + document retrieval
* Building an Agentic RAG workflow

### Module 12 — LangChain Fundamentals

* LangChain architecture
* Models
* Prompt templates
* Output parsers
* Chains
* Tools
* Retrievers
* Documents
* Memory concepts
* Runnable interface
* LCEL basics
* Building simple LLM applications
* Integrating custom Python functions

### Module 13 — Building Agents with LangChain

* LangChain agents
* Tool creation
* Tool decorators
* Agent executors
* Agent prompts
* ReAct agents
* Tool-calling agents
* Agent state
* Handling intermediate steps
* Error handling
* Custom tools
* Creating an end-to-end LangChain agent

### Module 14 — LangGraph Fundamentals

* Why LangGraph?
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
* Visualizing agent workflows

### Module 15 — Building Stateful Agents with LangGraph

* Agent state management
* Messages state
* Tool nodes
* Conditional routing
* Cyclic workflows
* Agent loops
* Checkpointing
* Persistence
* Conversation threads
* Human intervention
* Retry logic
* Error nodes
* Building a complete LangGraph agent

### Module 16 — Planning & Reasoning Agents

* Task decomposition
* Planner-executor pattern
* Plan-and-execute agents
* ReAct agents
* Router agents
* Reflection pattern
* Critic agents
* Self-correction
* Retry and refinement
* Dynamic planning
* Goal tracking
* Execution monitoring

### Module 17 — Multi-Agent Systems

* Single-agent vs multi-agent
* Agent specialization
* Supervisor agents
* Worker agents
* Router pattern
* Hierarchical agents
* Agent-to-agent communication
* Shared state
* Task delegation
* Parallel agents
* Sequential agents
* Collaborative workflows
* Conflict resolution
* Multi-agent orchestration

### Module 18 — Human-in-the-Loop Agents

* Human approval workflows
* Agent checkpoints
* Pause and resume
* Human validation
* Sensitive tool execution
* Approval before actions
* Editing agent state
* Escalation workflows
* Human feedback loops

### Module 19 — External Tools & API Integration

* REST APIs as tools
* Search APIs
* Weather APIs
* Database tools
* File system tools
* Web search tools
* Calculator tools
* Email tools
* Calendar tools
* Custom business APIs
* Authentication
* Tool timeouts
* Tool retries

### Module 20 — Database Agents

* SQL databases with agents
* Connecting Python to SQL
* Database schema understanding
* Natural language to SQL
* Query generation
* Query execution
* Query validation
* Read-only database agents
* Guardrails for SQL
* Returning structured results
* Building a SQL analytics agent

### Module 21 — Web Search & Research Agents

* Search tools
* Query generation
* Search result processing
* Web content extraction
* Source selection
* Multi-step research
* Comparing multiple sources
* Summarization
* Citation handling
* Research planning
* Building a research agent

### Module 22 — MCP Fundamentals

* What is Model Context Protocol
* MCP architecture
* MCP client
* MCP server
* Tools
* Resources
* Prompts
* Connecting agents to MCP servers
* Exposing Python functions through MCP
* Calling external MCP tools
* Building a basic MCP server in Python

### Module 23 — Agent Communication & A2A Concepts

* Agent-to-agent communication
* Agent discovery
* Agent capabilities
* Task delegation
* Message exchange
* Agent interoperability
* Remote agents
* A2A architecture concepts
* Multi-agent communication patterns

### Module 24 — Guardrails, Safety & Reliability

* Input validation
* Output validation
* Prompt injection
* Tool misuse
* Data leakage
* Sensitive information handling
* Permission boundaries
* Tool allowlists
* Human approval
* Maximum iteration limits
* Timeout handling
* Retry policies
* Fallback models
* Safe agent design

### Module 25 — Observability & Evaluation

* Agent logging
* Tracing
* Token usage
* Latency
* Cost tracking
* Tool-call monitoring
* Agent execution traces
* Prompt evaluation
* Response quality
* Tool-selection accuracy
* RAG evaluation
* Agent success metrics
* Debugging agent workflows

### Module 26 — Productionizing Agentic AI

* Project structure
* Configuration management
* Environment variables
* Secrets management
* API layer with FastAPI
* Async agent execution
* Logging
* Exception handling
* Docker basics
* Deployment concepts
* Scaling agents
* Session management
* Authentication
* Rate limiting
* Caching
* Cost optimization

### Module 27 — Final Agentic AI Project

**Build a Multi-Tool Enterprise AI Assistant using Python**

* LLM integration
* Structured outputs
* Custom Python tools
* Web/search tool
* Document RAG
* Vector database
* SQL/database tool
* Conversation memory
* LangGraph workflow
* Planner/router agent
* Multiple specialized agents
* Human approval step
* MCP integration
* Error handling and retries
* Logging and tracing
* FastAPI endpoint
* Production-ready project structure

### Recommended Course Flow

**GenAI & LLMs → Python LLM APIs → Prompting → Structured Output → Tool Calling → Agents → Memory → Embeddings → RAG → Agentic RAG → LangChain → LangGraph → Planning → Multi-Agent → MCP/A2A → Guardrails → Evaluation → Deployment → Final Project**
