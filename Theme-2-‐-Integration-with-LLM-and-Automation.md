Description: Focus on integrating the LLM API and automating the process of sending logs and receiving responses.

Useful references to use in the beggining:
[ChatGPT API Quickstart](https://platform.openai.com/docs/quickstart) ; [ChatGPT API Docs](https://platform.openai.com/docs/overview)

## Epic 2.1 - Automating the Extraction and Sending of Logs to LLM
This epic outlines the development of a comprehensive log management and conversational data archival system. The system will automate repository monitoring, log collection, sequence-based log transmission to an LLM API, and long-term storage of interactions and responses. This enables a scalable solution for managing repository logs, integrating with the LLM for real-time analysis, and archiving interaction history for insights and traceability.

### User Story 2.1.1 - Automatically Collect Logs
As a user,
I want to start collecting logs from multiple sources with a single command,
So that I can automate the process without having to intervene manually. 

### User Story 2.1.2 - Send logs to LLM via API
As a developer,
I want to send the collected logs to the LLM API using an automated script,
So that I can get answers without having to send any message. 

### User Story 2.1.3 - Maintain Conversation History
As a developer,
I want to store the history of all conversations and logs sent to the LLM,
So that I can have a database for future queries and further analyses. 

### User Story 2.1.4 - Automate the Sending of Several Logs in Sequence
As a user,
I want the system to automatically send a sequence of logs to the LLM,
So that the analysis process is continuous. 



## Epic 2.2 - Develop Prompts and Validate Pattern Analysis
This epic focuses on developing a flexible pattern analysis system within an LLM-powered log monitoring application. The system will provide users with predefined prompts for pattern analysis and facilitate comparisons between LLM-detected patterns and known patterns documented in repositories. This enables a more efficient approach to analyzing log data, ensuring accuracy and relevance in detecting potential issues or trends.

### User Story 2.2.1 - Create Basic Prompts for Analysing Patterns
As a user,
I want to use a predefined prompt to instruct the LLM to look for patterns in the logs,
So that I can perform the initial analysis without having to write complex prompts. 

### User Story 2.2.2 - Comparing Detected Patterns with Known Patterns
As an analyst,
I want to compare the patterns detected by the LLM with the patterns documented in the repositories from which the logs were obtained,
So that I can validate the accuracy of the LLM's analysis. 
