# NewsAgent Crew

## Overview

In today's rapidly evolving media landscape, the demand for high-quality, data-driven news content has never been greater. Traditional newsrooms face unprecedented challenges: information overload, the need for real-time fact-checking, and the pressure to maintain editorial standards while adapting to digital consumption patterns. This NewsAgent Crew addresses these critical needs by deploying a sophisticated multi-agent AI system that combines web research capabilities with advanced content evaluation tools. The system leverages SerperDevTool for real-time web research, PatronusEvalTool for rigorous content quality assessment, and a three-stage pipeline (research → writing → review) that ensures both accuracy and editorial excellence. By automating the research and initial content creation process while maintaining human-level editorial oversight, this agent system not only accelerates content production but also enhances quality through systematic evaluation, making it an essential tool for modern news organizations seeking to maintain competitive advantage in the digital age.

## Installation

Ensure you have Python >=3.11 installed on your system. This project uses [UV](https://docs.astral.sh/uv/) for dependency management and package handling.

First, if you haven't already, install uv:

```bash
pip install uv
```

Next, navigate to your project directory and install the dependencies:

```bash
pip install -r requirements.txt
```

### Configuration

Create a `.env` file in the project root with the following API keys:

```env
OPENAI_API_KEY=your_openai_api_key_here
SERPER_API_KEY=your_serper_api_key_here
PATRONUS_API_KEY=your_patronus_api_key_here
```

**Customizing the agents:**
- Modify `src/news_agent/config/agents.yaml` to define your agents
- Modify `src/news_agent/config/tasks.yaml` to define your tasks
- Modify `src/news_agent/crew.py` to add your own logic, tools and specific args
- Modify `src/news_agent/main.py` to add custom inputs for your agents and tasks

## Running the Project

To run the NewsAgent crew, execute from the project root:

```bash
cd /home/renegarcia/Documents/ai-agent/news_agent
PYTHONPATH=src python3 -m news_agent.main
```

This command initializes the NewsAgent Crew with a three-stage pipeline:
1. **Research Task**: Web research using SerperDevTool
2. **Writing Task**: Content creation with PatronusEvalTool quality assessment
3. **Review Task**: Editorial review with final quality evaluation

The system will generate a `report.md` file with the final newsletter content.

## Agent Architecture

The NewsAgent Crew consists of three specialized AI agents:

- **Researcher**: Conducts web research using SerperDevTool to gather current information
- **Writer**: Transforms research into engaging newsletter content with quality evaluation
- **Reviewer**: Performs editorial review with final quality assessment using PatronusEvalTool

Each agent operates sequentially, ensuring comprehensive content development and quality control.

## Support

For support, questions, or feedback regarding the NewsAgent Crew or crewAI:
- Visit our [documentation](https://docs.crewai.com)
- Reach out to us through our [GitHub repository](https://github.com/joaomdmoura/crewai)
- [Join our Discord](https://discord.com/invite/X4JWnZnxPb)
- [Chat with our docs](https://chatg.pt/DWjSBZn)

Let's create wonders together with the power and simplicity of crewAI.