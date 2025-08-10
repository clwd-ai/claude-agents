# Clwd Cloud - Specialized Claude Code Agents

A comprehensive collection of specialized Claude Code agents designed for building the Clwd Cloud platform - a freemium cloud service that provides instant Claude Code environments with zero local setup.

## 🎯 Overview

These agents are purpose-built for the Clwd Cloud project, providing expert-level assistance across all technical domains required to build a scalable, secure, and user-friendly cloud service. Each agent is a specialist in their domain while maintaining integration points with the broader system architecture.

## 📋 Agent Collection

### Core Infrastructure Agents

| Agent | Description | Key Technologies |
|-------|-------------|------------------|
| [**Authentication & User Management**](./authentication-user-management-agent.md) | OAuth 2.0/3.0, JWT security, multi-tenant isolation, GDPR compliance | FastAPI, PyJWT, OAuth 2.0/3.0, Redis |
| [**Container Orchestration**](./container-orchestration-agent.md) | Multi-tenant Docker systems, resource isolation, security hardening | Docker, cgroups, AppArmor, Kubernetes |
| [**VPS Provisioning**](./vps-provisioning-agent.md) | Hetzner Cloud integration, automated provisioning, cost optimization | Hetzner Cloud API, Terraform, Ansible |
| [**DNS & Networking**](./dns-networking-agent.md) | Dynamic subdomains, SSL automation, global traffic routing | Cloudflare API, Let's Encrypt, CDN |

### Application & API Agents

| Agent | Description | Key Technologies |
|-------|-------------|------------------|
| [**CLI Client**](./cli-client-agent.md) | Modern CLI development, OAuth integration, cross-platform support | Node.js, TypeScript, Commander.js |
| [**Instance Management API**](./instance-management-api-agent.md) | REST API design, CRUD operations, background processing | FastAPI, SQLAlchemy 2.0, Celery |
| [**Database & Models**](./database-models-agent.md) | Multi-tenant database architecture, audit trails, performance optimization | PostgreSQL, SQLAlchemy 2.0, Alembic |

### Business & Operations Agents

| Agent | Description | Key Technologies |
|-------|-------------|------------------|
| [**Billing & Subscription**](./billing-subscription-agent.md) | Stripe integration, usage-based billing, revenue optimization | Stripe API, FastAPI, Analytics |
| [**Security Hardening**](./security-hardening-agent.md) | Zero-trust architecture, container security, compliance | AppArmor, SELinux, Fail2ban, OPA |
| [**Monitoring & Logging**](./monitoring-logging-agent.md) | Observability, metrics collection, distributed tracing | Prometheus, Grafana, OpenTelemetry |

## 🏗️ Architecture Overview

The Clwd Cloud platform implements a **two-tier system**:

- **Free Tier**: Multi-tenant Docker containers on shared VPS hosts
- **Premium Tier**: Dedicated VPS instances with enhanced features

### Key Components

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   CLI Client    │    │   FastAPI API   │    │  Container/VPS  │
│                 │    │                 │    │   Orchestration │
│ • OAuth Flow    │◄──►│ • Authentication│◄──►│                 │
│ • Instance Mgmt │    │ • Instance CRUD │    │ • Multi-tenant  │
│ • SSH Access    │    │ • Billing       │    │ • Security      │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                              │
                              ▼
                    ┌─────────────────┐
                    │   PostgreSQL    │
                    │                 │
                    │ • Multi-tenant  │
                    │ • Audit Trails  │
                    │ • Usage Metrics │
                    └─────────────────┘
```

## 🚀 Getting Started

### Prerequisites

- Python 3.11+
- Node.js 20+
- Docker & Docker Compose
- PostgreSQL 15+
- Redis 7+

### Using These Agents

Each agent is designed to be used with [Claude Code](https://claude.ai/code) to provide expert-level assistance in their specific domain:

1. **Choose the appropriate agent** for your current task
2. **Load the agent** in Claude Code using the agent file
3. **Leverage the agent's expertise** for implementation, debugging, or optimization

### Example Usage

```bash
# Working on authentication features
claude-code --agent authentication-user-management-agent.md

# Implementing container orchestration
claude-code --agent container-orchestration-agent.md

# Setting up monitoring and observability
claude-code --agent monitoring-logging-agent.md
```

## 🔧 Implementation Phases

The agents support the three-phase implementation plan outlined in the Clwd Cloud PRD:

### Phase 1: MVP (4 weeks)
- **CLI Client Agent**: Modify clwd client for cloud API integration
- **Authentication Agent**: GitHub OAuth and user management
- **Container Orchestration Agent**: Multi-tenant container system
- **DNS & Networking Agent**: Cloudflare integration for subdomains
- **Instance Management API Agent**: Core CRUD endpoints

### Phase 2: Production Ready (2 weeks)
- **VPS Provisioning Agent**: Premium tier with dedicated instances
- **Billing & Subscription Agent**: Stripe integration and payment processing
- **Security Hardening Agent**: Enhanced security and compliance
- **Database & Models Agent**: Production database optimization
- **Monitoring & Logging Agent**: Comprehensive observability

### Phase 3: Scale & Polish (2 weeks)
- **All Agents**: Advanced features, optimization, and scaling
- Auto-scaling, advanced CLI features, analytics, and enterprise capabilities

## 🛡️ Security Features

Every agent incorporates security best practices:

- **Zero-trust architecture** with continuous verification
- **Multi-tenant isolation** at every layer
- **Comprehensive audit trails** for compliance
- **Security hardening** by default
- **GDPR compliance** built-in

## 📊 Key Metrics & SLOs

The platform is designed around these service level objectives:

- **Provisioning Time**: <60 seconds (free tier), <120 seconds (premium)
- **API Availability**: 99.9% uptime SLA
- **API Response Time**: <200ms average
- **Security**: Zero data breaches, comprehensive isolation

## 💰 Pricing Model

- **Free Tier**: 2 instances, 24h auto-destroy, 50h/month
- **Premium Tier**: $19/month, 10 instances, unlimited runtime, dedicated resources

## 🤝 Contributing

These agents are specifically designed for the Clwd Cloud project. To contribute:

1. **Study the PRD**: Review `newplan.md` for project context
2. **Understand agent patterns**: Each agent follows consistent structure and expertise
3. **Maintain integration**: Ensure agents work together cohesively
4. **Security first**: All contributions must maintain security standards

## 📚 Documentation

### Agent Structure

Each agent follows this structure:

```yaml
---
name: agent-name
description: When and how to use this agent
examples: Real-world usage scenarios
color: visual-identifier
---

# Agent content with:
- Core competencies
- Technical implementation approaches  
- Libraries and tools
- Communication style
- Development philosophy
```

### Integration Points

Agents are designed to work together:

- **Authentication ↔ Instance Management**: User context and permissions
- **Container Orchestration ↔ VPS Provisioning**: Resource allocation strategies  
- **DNS & Networking ↔ Security**: Network isolation and SSL automation
- **Billing ↔ Monitoring**: Usage tracking and cost optimization
- **All Agents ↔ Database**: Centralized data management

## 🔗 Related Projects

- **[Clwd Cloud PRD](./newplan.md)**: Complete product requirements and architecture
- **[CLAUDE.md](./CLAUDE.md)**: Development guidance for the Clwd Cloud project
- **[Anthropic Claude Code](https://claude.ai/code)**: The AI coding assistant these agents are designed for

## 📄 License

This collection is part of the Clwd Cloud project. Please refer to the main project license.

---

**Built with ❤️ for the Clwd Cloud platform - making Claude Code environments accessible to everyone.**