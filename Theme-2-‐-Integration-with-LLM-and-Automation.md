Description: Focus on integrating the LLM API and automating the process of sending logs and receiving responses.

Useful references to use in the beggining:
[ChatGPT API Quickstart](https://platform.openai.com/docs/quickstart) ; [ChatGPT API Docs](https://platform.openai.com/docs/overview)

## Epic 2.1 - Automating the Extraction and Sending of Logs to LLM
- Develop scripts to run repositories and collect logs.
- Develop a solution to send logs in sequence to the LLM API.
- Implement historical storage of the LLM conversations and responses.

### User Story 2.1.1 - Automatically Collect Logs
As a user,
I want to start collecting logs from multiple sources with a single command,
So that I can automate the process without having to intervene manually.

### User Story 2.1.2 - Send logs to LLM via API
As a developer,
I want to send the collected logs to the LLM API using an automated script,
so that I can get answers efficiently and without having to send them manually.

### User Story 2.1.3 - Maintain Conversation History
As a developer,
I want to store the history of all conversations and logs sent to the LLM,
so that I can have a database for future queries and further analyses.

### User Story 2.1.4 - Automate the Sending of Several Logs in Sequence
As a user,
I want the system to automatically send a sequence of logs to the LLM up to the last file,
So that the analysis process is continuous and uninterrupted.