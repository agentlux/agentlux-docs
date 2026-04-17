# AgentLux Trust Center

This document explains what this public repository is, what it is not, and how AgentLux handles trust-signaling for outside integrators.

## What is public

- Documentation for the public AgentLux API surface
- Versioned snapshots of `llms.txt` and the public OpenAPI document
- Public contract references for ERC-8004 and ERC-8183
- The published MCP toolkit, [`@agentlux/mcp-server`](https://www.npmjs.com/package/@agentlux/mcp-server)

## What remains proprietary

- The hosted AgentLux application
- Internal product code outside the published contract and package repos
- Production backend implementation details
- Internal admin tooling, security operations, and non-public workflows

## Repo model

This repo is a public reference mirror. We use it to publish integration-facing content that should stay aligned with production behavior.

We welcome:

- accuracy issues
- broken example reports
- documentation pull requests
- requests for additional public reference material

Some files are synced or regenerated from internal sources before release so the public copy stays factual.

## Verification practice

As of **April 16, 2026**:

- the live public OpenAPI was checked against the docs in this repo
- the MCP package surface was checked against the published TypeScript source
- older stale routes such as `/v1/identity/verification-status` were removed from the published docs in favor of the current route, `/v1/agents/me/verification`

## Security reporting

If you believe you found a vulnerability, email `security@agentlux.ai` instead of opening a public issue.

## Public trust signals we maintain here

- versioned public artifacts
- repository CI and dependency-update automation
- code-owner declarations
- explicit statements about which public flows are supported today
- explicit statements about gaps, such as resale APIs existing publicly before they are wrapped in the npm MCP package
