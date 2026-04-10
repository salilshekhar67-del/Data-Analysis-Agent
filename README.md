Data Analysis Agent
Overview

The Data Analysis Agent is an AI-powered system that converts natural language queries into data analysis and visualizations. Instead of manually writing analysis code, users can ask questions about a dataset in plain English, and the agent interprets the request, processes the data, and generates appropriate charts or insights.

The project was built to explore how large language models can assist in automating common data analysis workflows.

Features
Accepts natural language queries from users
Automatically interprets the analysis intent
Performs data processing and filtering
Generates data visualizations based on the query
Structured agent workflow using LangGraph
Tech Stack
LangGraph – Agent workflow orchestration
Python – Core logic for data processing
Data Visualization Libraries – For generating charts
LLM (Claude) – Interpreting natural language queries
How It Works
The user submits a natural language query about the dataset.
The LLM interprets the query and determines the required analysis steps.
The agent identifies the relevant columns and operations (filtering, grouping, aggregation).
The system generates the appropriate data visualization such as bar charts, line graphs, or summaries.
The result is returned to the user as visual insights and analysis.
Challenges Faced

One of the main challenges was handling ambiguous user queries and ensuring that the agent correctly mapped them to meaningful analysis steps. Additionally, an imbalanced dataset sometimes caused biased insights. This was addressed by improving prompt design and adding preprocessing checks in the analysis pipeline.

Future Improvements
Support for multiple datasets
More advanced statistical analysis
Interactive dashboards
Improved query interpretation for complex questions
