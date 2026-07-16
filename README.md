# ReCache Windows Beta

ReCache is a private local memory system for AI tools, coding assistants and long-running projects.

It stores useful context such as project decisions, preferences, notes and previous work so compatible AI tools can retrieve that information across new chats and sessions.

ReCache is not an AI or a large language model. It is a memory layer that works alongside compatible AI tools.

## Download

Download the latest Windows beta from the **Releases** section:

https://github.com/robertestevez/recache-beta/releases/tag/v1.21-beta.1

Under **Assets**, download:

`ReCache-v1.21-beta.1-windows-x64.zip`

Extract the entire ZIP into a folder, then open:

`ReCache.exe`

Keep all extracted files together. Do not move `ReCache.exe` out of the folder by itself.

## What the beta includes

* A standalone Windows desktop application
* A local Memory Palace for creating and managing memories
* Memory creation, editing, renaming and deletion
* Semantic memory search and retrieval
* MCP support for compatible AI tools
* A local gateway for OpenWebUI
* Optional local AI testing for users who already have Ollama installed

## What we would like you to test

Please use ReCache normally and let us know:

* How easy it was to download, extract and set up
* Whether the interface was easy to understand
* Whether creating, editing and searching memories worked correctly
* How accurate and useful the retrieved memories were
* Whether ReCache remembered the right information
* Whether anything important was missing or irrelevant
* How well it worked after closing and reopening the application
* How well it worked after restarting your computer
* Whether connecting another AI tool was clear or confusing
* Whether you experienced crashes, errors or unexpected behaviour
* What features you would like to see added
* What parts of the experience could be improved

Any honest feedback is useful, including things that were confusing, unnecessary or difficult to use.

## Optional Ollama testing

Ollama and AI models are not included with ReCache.

People who already use Ollama can optionally test the local AI features after installing the required models:

```powershell
ollama pull nomic-embed-text
ollama pull llama3.2
```

Then open ReCache and run **Local AI Test** from the Connect tab.

## Connecting another AI tool

ReCache can provide memory through MCP and other local interfaces.

Compatible AI tools may require a one-time setup inside that tool’s settings.

The **Connect** tab currently checks connection status and tests integrations. It does not automatically configure every AI application yet.

Keep ReCache running while another tool is using its memory.

## Known beta limitations

* Windows-only developer beta
* No installer yet
* Not currently code-signed
* Windows may display an unfamiliar publisher warning
* Some integrations may require manual setup
* Clean-machine testing across different Windows systems is still underway

## Reporting feedback or problems

For general feedback, bug reports and feature requests, please use the **Issues** tab on this GitHub repository.

When reporting an issue, please include:

* Your Windows version
* What you were trying to do
* The steps that caused the issue
* What you expected to happen
* What happened instead
* Any useful error messages or screenshots

You may test ReCache using disposable data, copied project information or your own personal memories.

If you choose to use private conversations, personal memories or workplace information, please remove or hide any sensitive context before posting it publicly unless you are comfortable sharing it.

Please do not include passwords, API keys, private memories, personal documents, workplace information or sensitive file paths in a public issue.

Please do not send feedback through Discord direct messages.
