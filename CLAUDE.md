# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Clwd Cloud** is a freemium cloud service that provides instant Claude Code environments with zero local setup. This is currently in the planning phase, as evidenced by the Product Requirements Document (PRD) in `newplan.md`.

## Development Status

This repository contains only planning documentation:
- `newplan.md`: Comprehensive PRD outlining the full Clwd Cloud architecture and implementation plan

## Architecture (Planned)

### Core Components
- **Clwd CLI Client**: Modified version of existing clwd tool to connect to cloud service instead of local provisioning
- **Clwd Cloud API**: FastAPI backend managing authentication, provisioning, and billing  
- **Multi-tenant Container System**: Docker-based isolation on shared hosts for free tier
- **Premium VPS System**: Dedicated Hetzner instances for paying customers

### Two-Tier System
- **Free Tier**: Multi-tenant Docker containers on shared VPS hosts (0.5 CPU, 1GB RAM, 24hr auto-destroy)
- **Premium Tier**: Dedicated VPS instances with configurable sizes and unlimited runtime

### Key Technical Decisions
- OAuth authentication (GitHub/Google) replacing local API key management
- DNS subdomain pattern: `{project}-{user-id}.clwd.app` (free), `{project}-{user-id}.pro.clwd.app` (premium)
- Container-based isolation with cgroups resource limits
- Pre-built snapshots for sub-60 second provisioning
- Automatic HTTP server in containers serving `/app` directory

## Implementation Phases

As outlined in the PRD:
1. **Phase 1 (4 weeks)**: MVP with modified client, multi-tenant containers, GitHub OAuth
2. **Phase 2 (2 weeks)**: Production-ready with premium tier, billing, enhanced security  
3. **Phase 3 (2 weeks)**: Scale & polish with auto-scaling, advanced features

## Key CLI Commands (Planned)

```bash
clwd auth login                    # OAuth authentication with cloud service
clwd init <name> [options]         # Create new instance (auto-opens)
clwd open <name>                   # Reopen existing instance  
clwd list                          # List all user instances
clwd destroy <name>                # Delete instance
clwd upgrade <tier>                # Change subscription tier
```

## Security Considerations

- Container-level process isolation
- Network segmentation via Docker
- SSH key-based authentication only
- Credential transfer without persistence
- Resource quotas via cgroups

## Next Steps

This repository appears to be in the initial planning phase. To begin implementation, the development team should:
1. Set up the repository structure for the planned components
2. Initialize the FastAPI backend project
3. Modify the existing clwd CLI client
4. Implement the multi-tenant container orchestration system