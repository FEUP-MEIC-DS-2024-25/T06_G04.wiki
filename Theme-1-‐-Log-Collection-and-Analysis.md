Description: This theme focuses on obtaining data, storing it, and preparing logs for analysis by LLM.

## Epic 1.1 - Collect and Store Logs from Different Sources
- Searching for and running Docker repositories.
- Monitor system calls with application profilers.
- Capture network packets with Wireshark.
- Store logs in an appropriate format for analysis.

### User Story 1.1.1 - Collecting Logs from Docker Repositories
As a software engineer,
I want to run Docker repositories automatically and collect logs from each container,
so that I can use these logs to detect patterns in distributed services.

### User Story 1.1.2 - Network Package Capture with Wireshark
As a network analyst,
I want to capture network packets on my loopback interface using Wireshark,
so that I can analyse network traffic and collect data for the LLM.

### User Story 1.1.3 - Collecting System Calls with Application Profilers
As a software engineer,
I want to monitor system calls and log function and method calls from applications with a profiler,
so that I can identify patterns of execution and performance in the logs.

### User Story 1.1.4 - Storing Logs in a Standardized Format
As a developer,
I want all logs to be stored in a standardised format (JSON/CSV),
so that I can make it easier for LLM to send and analyse the logs.