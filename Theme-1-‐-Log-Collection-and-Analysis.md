Description: This theme focuses on obtaining data, storing it, and preparing logs for analysis by LLM.

## Epic 1.1 - Collect and Store Logs from Different Sources
This epic outlines the development of an automated system to manage Docker repositories, monitor system activity, capture network traffic, and store log data in a structured format for in-depth analysis. The framework is designed to streamline Docker container management, enhance system performance insights through profiling, capture network packets for security and performance monitoring, and ensure logs are stored in a standardized format for future analysis.

### User Story 1.1.1 - Collecting Logs from Docker Repositories
As a software engineer,
I want to run Docker repositories,
So that I can extract logs. 

### User Story 1.1.2 – Detect Patterns from Logs
As a software engineer,
I want to collect logs,
So that I can detect patterns in distributed services.

### User Story 1.1.3 - Network Package Capture with Wireshark
As a network analyst,
I want to capture network packets on my loopback interface using Wireshark,
so that I can collect data for the LLM.

### User Story 1.1.4 - Collecting System Calls with Application Profilers
As a software engineer,
I want to monitor system calls from applications with a profiler,
so that I can identify patterns of execution in the logs.

### User Story 1.1.5 - Collecting Method Calls with Application Profilers
As a software engineer,
I want to monitor method calls from applications with a profiler,
so that I can identify patterns of performance in the logs.

### User Story 1.1.6 - Collecting Log Functions with Application Profilers
As a software engineer,
I want to monitor log functions from applications with a profiler,
so that I can identify patterns of execution in the logs.

### User Story 1.1.7 - Storing Logs in a Standardized Format
As a developer,
I want all logs to be stored in a standardized format (JSON/CSV),
so that it is easier to analyze the logs.
