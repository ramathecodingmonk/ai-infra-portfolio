# ai-infra-portfolio
## AI AGENT ARCHITECTURE
1. Interface and Channels
-> chat UI
-> APIs
-> Slack/workspace apps

2. Planning and Orchestration
The layer that decides how the agent should reason, plan and execute tasks
-> LangGraph
-> CrewAI
-> Mastra

3.Memory & context
Helps the agent maintain useful information across interactions.
-> Short-term memory
-> Long-term memory
-> Vector databases
-> Retrieval
-> Prompt Caching

4. Models
The reasoning engine behind the agent
-> claude
-> GPT
-> Gemini
-> Llama

5. Tools and Actions
This is what allows an agent to actually do things
-> web browsing
-> code execution
-> GitHub
-> SQL/Databases
-> APIs

6. State & Data
The infrastructure that sores information and application state
-> PostgresSQL
-> Redis
-> Object storage
-> Vector Databases

7. Observability, Safety and Evals
You need to know what your agent is oding and whether it is reliable
-> Tracing
-> Logs
-> Guardrails
-> Evaluations
-> Performance monitoring

8. Deployment
finally, the system needs somewhere to run
-> Docker
-> Kubernetes
-> AWS
-> Vercel
-> cloudflare