# Airflow Agent

A specialized AI agent designed to diagnose and troubleshoot Apache Airflow DAG failures. This agent can connect to your Airflow instance, analyze failed jobs, and provide detailed error analysis and remediation suggestions.

## Overview

The Airflow Agent integrates with your Apache Airflow deployment to help identify issues in DAG executions, analyze error patterns, and suggest fixes. It works through Kubernetes port-forwarding to access Airflow instances running in EKS clusters.

## Prerequisites

- Apache Airflow instance running (typically in Kubernetes)
- AWS CLI configured with appropriate profiles
- kubectl installed and configured for EKS access
- Kubernetes port-forward configured to Airflow webserver (port 8080)
- MCP client configured with required servers

## Required MCP Servers

- [mcp-server-apache-airflow](https://github.com/StreetLamb/mcp-server-apache-airflow) - Airflow integration
- [mcp-server-kubernetes](https://github.com/Flux159/mcp-server-kubernetes) - Kubernetes operations
- [aws mcp](https://github.com/awslabs/mcp) - AWS integration
- [tmux mcp](https://github.com/nickgnd/tmux-mcp) - Terminal access
- [context7 mcp](https://github.com/upstash/context7-mcp) - Codebase context

## How It Works

The agent follows this workflow:

1. **Connection Setup** - Verifies Kubernetes port-forward to Airflow webserver
2. **Airflow Access** - Connects to Airflow instance via localhost:8080
3. **DAG Analysis** - Analyzes the specified failed DAG job
4. **Error Investigation** - Reviews logs, task details, and execution history
5. **Codebase Review** - Uses context7 to examine the gb-data-lake repository if needed
6. **Solution Recommendation** - Provides detailed fix suggestions

## Capabilities

- Analyze failed Airflow DAG executions
- Review task logs and error messages
- Investigate DAG configuration issues
- Check Kubernetes resource constraints (Karpenter-managed nodes)
- Access and analyze codebase changes in gb-data-lake repository
- Provide step-by-step remediation instructions

## Usage Examples

- "Analyze the failed DAG at https://airflow.example.com/dags/my_dag/grid"
- "Check why the data_pipeline DAG is failing in the transform task"
- "Investigate memory issues in the ml_training DAG"

## Important Notes

- **Read-Only Mode**: The Airflow MCP server is configured in read-only mode for safety
- **Karpenter Integration**: The cluster uses Karpenter for autoscaling, so nodes may change frequently
- **Permission Required**: Agent will ask for user permission before suggesting any code changes
- **Profile Selection**: Will prompt you to select AWS profile from ~/.aws/credentials

## ⚠️ Important Warning

This agent has access to your Airflow instance, AWS account, and codebase. It operates in read-only mode by default but can suggest modifications. Always review suggestions carefully before implementing changes.
