# Multi-Agent Economic Data Analysis

A sophisticated multi-agent system for economic data analysis using Google's ADK (Agent Development Kit) and various data sources.

## Features

- **Multi-Agent Architecture**: Specialized agents for data collection, analysis, and visualization
- **Real-time Data**: Integration with Yahoo Finance and FRED API
- **Advanced Analytics**: Trend analysis, volatility metrics, correlation studies
- **Interactive Dashboards**: Plotly-based visualizations
- **Google Cloud Integration**: Vertex AI for advanced ML capabilities

## Project Structure

economic-multiagent-analysis/

├── README.md

├── requirements.txt

├── setup.py

├── src/

│   ├── __init__.py

│   ├── agents/

│   │   ├── __init__.py

│   │   ├── data_collector.py

│   │   ├── economic_analyzer.py

│   │   ├── visualization_agent.py

│   │   └── coordinator.py

│   ├── data/

│   │   ├── __init__.py

│   │   └── schemas.py

│   ├── utils/

│   │   ├── __init__.py

│   │   └── helpers.py

│   └── examples/

│       ├── __init__.py

│       ├── basic_analysis.py

│       └── advanced_workflow.py

├── tests/

│   ├── __init__.py

│   └── test_agents.py

├── notebooks/

│   └── demo.ipynb

└── config/

   └── agent_config.yaml

## Quick Start

1. **Install dependencies**:
```bash
pip install -r requirements.txt
