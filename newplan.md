# Clwd Cloud: Product Requirements Document

## Product Overview

**Clwd Cloud** is a freemium cloud service that provides instant Claude Code environments with zero local setup. Users get their own remote Claude Code instances with live preview URLs, SSH access, and automatic credential management. The service eliminates the need for local Hetzner API keys and offers a seamless upgrade path from free shared hosting to premium dedicated instances.

## Core Value Proposition

- **Zero Setup**: No local API keys, no provider accounts - just authenticate and code
- **Instant Access**: Sub-60 second provisioning via pre-built snapshots
- **Live Preview**: Automatic subdomain creation with real-time file serving
- **Freemium Model**: Free tier with generous limits, premium for dedicated resources
- **Seamless Workflow**: Identical to local clwd experience but cloud-hosted

## Architecture Overview

### Two-Tier System
- **Free Tier**: Multi-tenant Docker containers on shared VPS hosts
- **Premium Tier**: Dedicated VPS instances (optionally Docker-managed)
- **No Local Provisioning**: All infrastructure managed centrally

### Core Components
- **Clwd CLI Client**: Modified to connect to cloud service instead of local provisioning
- **Clwd Cloud API**: FastAPI backend managing authentication, provisioning, and billing
- **Multi-tenant Container System**: Docker-based isolation on shared hosts
- **Premium VPS System**: Dedicated Hetzner instances for paying customers

## User Workflows

### Initial Setup Workflow
```bash
# User installs clwd (existing or updated client)
npm install -g @anthropic-ai/clwd

# Authenticate with cloud service (replaces local API key setup)
clwd auth login
# Opens browser to OAuth (GitHub/Google) → returns to CLI when complete

# User is now ready to create instances
```

### Free Tier Workflow
```bash
# Create new project (provisions container on shared host)
clwd init my-project
# → API creates Docker container with Claude Code
# → Creates DNS subdomain: my-project-user123.clwd.app
# → Transfers user's Claude credentials
# → Automatically opens SSH connection to container
# → Claude Code launches interactively in /app directory
# → HTTP server serves /app on subdomain

# Later: Reopen existing project
clwd open my-project
# → Reconnects to existing container
# → Resumes Claude Code session

# List projects
clwd list
# → Shows all user's active instances with status and URLs

# Destroy project
clwd destroy my-project
# → Terminates container and removes DNS record
```

### Premium Tier Workflow
```bash
# Upgrade to premium (same commands, different backend)
clwd upgrade premium

# Create premium project (provisions dedicated VPS)
clwd init my-premium-project --tier premium
# → Creates dedicated Hetzner VPS (2-3 min initial setup)
# → Creates DNS subdomain: my-premium-project-user123.pro.clwd.app
# → Identical SSH + Claude Code experience
# → Higher resource limits and isolation

# Premium features
clwd init my-project --size large    # Larger instance sizes
clwd init my-project --region eu     # Region selection
clwd backup my-project               # Snapshot backups
```

### CLI Command Specification

#### Core Commands
```bash
clwd auth login                    # OAuth authentication with cloud service
clwd auth status                   # Show current authentication status
clwd auth logout                   # Clear local authentication

clwd init <name> [options]         # Create new instance (auto-opens)
clwd open <name>                   # Reopen existing instance  
clwd list                          # List all user instances
clwd destroy <name>                # Delete instance
clwd status <name>                 # Show instance details

clwd upgrade <tier>                # Change subscription tier
clwd billing                       # Show usage and billing info
```

#### Init Options
```bash
--tier <free|premium>              # Explicit tier selection
--size <small|medium|large>        # Instance size (premium only)
--region <us|eu>                   # Geographic region (premium only)  
--hardening <none|minimal|full>    # Security hardening level
--ttl <duration>                   # Auto-destroy after duration
```

#### Status Output Example
```bash
$ clwd status my-project
Name: my-project
Status: running
Tier: free
URL: https://my-project-user123.clwd.app
SSH: ssh claude-user@my-project-user123.clwd.app
Created: 2 hours ago
Resources: 0.5 CPU, 1GB RAM
Last Activity: 5 minutes ago
```

## Technical Architecture

### Client Modifications
- Remove local Hetzner API integration
- Add cloud service API client
- Maintain identical UX for `init` and `open` commands
- Add authentication flow for cloud service
- Add tier management and billing commands

### Cloud API Endpoints
```
POST /api/v1/auth/oauth/initiate    # Start OAuth flow
POST /api/v1/auth/oauth/callback    # Complete OAuth
GET  /api/v1/auth/status            # Check authentication

POST /api/v1/instances              # Create instance
GET  /api/v1/instances              # List user instances  
GET  /api/v1/instances/{id}         # Get instance details
DELETE /api/v1/instances/{id}       # Destroy instance

GET  /api/v1/users/profile          # User profile and subscription
POST /api/v1/users/upgrade          # Upgrade subscription tier
GET  /api/v1/users/billing          # Billing information and usage
```

### Free Tier Implementation
- **Container Orchestration**: Docker on shared VPS hosts
- **Resource Isolation**: cgroups limits (0.5 CPU cores, 1GB RAM per container)
- **DNS Management**: Cloudflare API for automatic subdomain creation
- **SSH Access**: Direct SSH to containers via custom sshd configuration
- **HTTP Serving**: Python HTTP server in each container serving /app directory
- **Credential Transfer**: Mount user's Claude credentials into container

### Premium Tier Implementation  
- **VPS Provisioning**: Direct Hetzner Cloud API for dedicated instances
- **Snapshot-based**: Pre-built images for sub-60 second provisioning
- **Size Options**: Multiple instance sizes (small: 2GB RAM, medium: 4GB, large: 8GB)
- **Region Support**: US and EU data centers
- **Enhanced Features**: Backups, custom domains, priority support

### Multi-tenant Container Specifications
```dockerfile
# Base: Ubuntu 24.04 with Claude Code pre-installed
# User: claude-user (non-root) with sudo access
# SSH: Key-based authentication only, no passwords
# HTTP: Python server on port 8080 serving /app
# Resources: Configurable CPU/memory limits via Docker
# Security: Hardened sshd_config, resource limits, network isolation
```

### DNS Subdomain Pattern
```
Free Tier: {project}-{user-id}.clwd.app
Premium: {project}-{user-id}.pro.clwd.app
Custom domains: {project}.{custom-domain} (premium feature)
```

## Security & Isolation

### Multi-tenant Security
- **Process Isolation**: Separate containers per user project
- **Network Isolation**: Docker network segmentation  
- **Resource Limits**: cgroups CPU/memory/disk quotas
- **File System**: Container-level isolation, no shared directories
- **SSH Hardening**: Key-only auth, rate limiting, fail2ban

### Credential Management
- **Claude Credentials**: Transferred securely during provisioning, not persisted
- **OAuth Tokens**: Standard JWT with refresh rotation
- **SSH Keys**: Generated per-container, not reused across instances
- **API Keys**: Centrally managed, never exposed to users

## Pricing & Business Model

### Free Tier Limits
- **Concurrent Instances**: 2 active containers
- **Instance Lifetime**: 24 hours auto-destroy
- **Resources**: 0.5 CPU cores, 1GB RAM, 10GB disk per instance
- **Monthly Usage**: 50 hours total runtime
- **Support**: Community forum only

### Premium Tier ($19/month)
- **Concurrent Instances**: 10 active instances
- **Instance Lifetime**: No auto-destroy (manual cleanup)
- **Resources**: Dedicated VPS with configurable sizes
- **Monthly Usage**: Unlimited
- **Features**: Backups, custom domains, region selection
- **Support**: Email support with SLA

### Usage-based Pricing (Future)
- Per-hour pricing for resources beyond base allocation
- Storage add-ons for larger projects
- Priority provisioning during high demand

## Success Metrics

### Technical Metrics
- **Provisioning Time**: <60 seconds for free tier, <120 seconds for premium
- **Uptime**: 99.5% availability SLA
- **Response Time**: <200ms API response times
- **Resource Utilization**: >70% efficient packing on shared hosts

### Business Metrics
- **Free to Premium Conversion**: Target 5% monthly conversion rate
- **Monthly Active Users**: Track engagement and retention
- **Customer Acquisition Cost**: Optimize through referrals and organic growth
- **Revenue per User**: Monitor premium tier value realization

## Implementation Phases

### Phase 1: MVP (4 weeks)
- [ ] Modify clwd client to use cloud API instead of local provisioning
- [ ] Implement multi-tenant container system on single shared host
- [ ] Basic authentication via GitHub OAuth
- [ ] Cloudflare DNS integration for subdomain creation
- [ ] Core API endpoints: create, list, destroy instances

### Phase 2: Production Ready (2 weeks)
- [ ] Multi-host container orchestration and load balancing
- [ ] Premium tier with dedicated VPS provisioning
- [ ] Billing integration with Stripe
- [ ] Enhanced security hardening and monitoring
- [ ] Comprehensive error handling and logging

### Phase 3: Scale & Polish (2 weeks)
- [ ] Auto-scaling host provisioning based on demand
- [ ] Advanced CLI features (backups, custom domains)
- [ ] Usage analytics and resource optimization
- [ ] Customer support tooling and documentation
- [ ] Performance optimization and caching

## Risk Mitigation

### Technical Risks
- **Resource Exhaustion**: Implement strict quotas and monitoring
- **Security Breaches**: Defense in depth with container isolation
- **Provider Downtime**: Multi-region deployment and failover
- **Abuse Prevention**: Rate limiting and usage pattern detection

### Business Risks
- **Low Conversion Rate**: Optimize free tier experience and upgrade prompts
- **High Infrastructure Costs**: Efficient resource packing and auto-scaling
- **Competition**: Focus on superior UX and Claude Code integration
- **Regulatory Compliance**: GDPR-compliant data handling from launch

This PRD defines a clear path from the current single-tenant clwd tool to a scalable cloud service that maintains the excellent user experience while removing barriers to adoption and providing sustainable revenue streams.