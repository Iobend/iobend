# Roadmap

This document outlines the strategic direction and planned features for IOBend. Our roadmap is subject to change based on community feedback and emerging technologies.

## Version 1.0 (Released)

The initial stable release focused on core developer environment diagnostics.

- **`doctor`**: Comprehensive environment diagnostics and health checks.
- **`auth`**: Centralized authentication management for various platforms and CLI tools.
- **`ui`**: Local interactive visual interface for exploring diagnostics.

## Version 2.x (Current Focus — v2.6.4)

Bringing unified developer workflows, encrypted secrets, scanning, and governed agent automation to IOBend.

- **Encrypted Local Vault**: AES-256-GCM secret storage separated from `.iobend/project.json` with authenticated backup encryption.
- **Multi-Ecosystem Security Scanning**: Monorepo-aware auditing across Node.js (`npm`/`pnpm`/`yarn`), Python, Go, and Rust with explicit incomplete-scan reporting.
- **Governed Autonomous Agent**: Detect → Analyze → Propose → Human Approval → Execute & Verify lifecycle with safety guardrails.
- **IDE & Infrastructure**: VS Code extension with stdin-based secret handling and multi-cloud Terraform engine.

## Version 2 (Completed Foundations)

Bringing intelligence and cloud connectivity to IOBend.

- **AI Troubleshooting**: Leverage LLMs to suggest fixes for complex environment issues.
- **Cloud Diagnostics**: Validate cloud environments (AWS, GCP, Azure) from the local machine.
- **Enterprise Support**: Team-wide configuration sharing and compliance validation.

## Version 3

Extensibility and ecosystem growth.

- **Premium Features**: Advanced analytics and historical reporting for teams.
- **Plugins**: A robust plugin system allowing developers to write custom diagnostic rules.
- **Marketplace**: A centralized hub for discovering and sharing community-built plugins and configurations.
