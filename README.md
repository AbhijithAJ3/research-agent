# Multi-Agent Research Assistant

A multi-agent AI research assistant built with CrewAI, Gemini 2.5 Flash, and Tavily Search.

The application takes a topic from the user, researches it using web search, converts the collected information into a structured article, and then reviews the article for clarity, grammar, and logical flow.

## Features

- Multi-agent AI workflow using CrewAI
- Web-based research using Tavily Search
- Gemini 2.5 Flash for LLM-powered agents
- Specialized Researcher, Writer, and Reviewer agents
- Researcher focuses on factual information
- Writer generates structured content from the research
- Reviewer improves clarity, grammar, and logical flow
- Interactive command-line interface
- Prevents the Writer and Reviewer agents from introducing new facts

## Architecture

```text
                    User
                      |
                      v
                 Enter Topic
                      |
                      v
              Research Agent
                      |
               Tavily Search
                      |
                      v
              Research Results
                      |
                      v
                Writer Agent
                      |
                      v
              Draft Article
                      |
                      v
               Review Agent
                      |
                      v
             Final Polished Article
