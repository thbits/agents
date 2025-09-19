# EKS Agent

A specialized AI agent designed to work with Kubernetes (k8s) clusters on AWS EKS. This agent can diagnose issues, review configurations, and help manage your EKS infrastructure.

## Prerequisites

- AWS CLI configured with appropriate permissions
- kubectl installed and configured
- Access to target EKS cluster(s)
- MCP client configured with required servers

## Required MCP Servers

- [tmux mcp](https://github.com/nickgnd/tmux-mcp) - Terminal access
- [aws mcp](https://github.com/awslabs/mcp) - AWS integration
- [mcp-server-kubernetes](https://github.com/Flux159/mcp-server-kubernetes) - Kubernetes operations

## How It Works

The agent follows this workflow:

1. **Terminal Access** - Accesses the terminal using tmux mcp
2. **AWS Connection** - Connects to your AWS account using aws mcp (must be configured in advance)
3. **Cluster Discovery** - Searches for the specified EKS cluster and retrieves its context
4. **Kubernetes Connection** - Connects to the cluster using mcp-server-kubernetes
5. **Health Check** - Verifies connection and performs basic cluster health checks

## Capabilities

- Review and diagnose Kubernetes errors
- Analyze cluster configurations
- Check AWS EKS settings and permissions
- Troubleshoot connectivity issues
- Monitor resource usage and health

## Usage Examples

- "Check the health of my EKS cluster 'production'"
- "Diagnose why pods are failing in the default namespace"
- "Review the configuration of my load balancer"

## ⚠️ Important Warning

This agent has access to your AWS account and Kubernetes clusters. Use carefully and ensure proper permissions are configured.
