# Isadora Health Check for Claude

Internal plugin for the agency team. It runs the health check of a website we maintain and explains the results. It works with any of our WordPress sites and is separate from the plugin for clients.

## Two parts

- **WordPress plugin** `isadora-health-check`, installed on every website: runs the checks, decides the status of each result and saves the runs.
- **Claude plugin** (this repository), installed once per person: starts the checks and explains the results.

## Install

1. On the website: install and activate **MCP Adapter** and **Isadora Health Check**.
2. In Claude: **Customize > Plugins > Add > Add marketplace > Add from a repository**, enter this repository's address and install **isadora-health-check**.
3. Ask Claude: "Connect a website for health checks". Repeat for each website.

## What you can ask

- "Run the health check for West Health"
- "What is new since the last health check?"
- "Show the last report"
- "Check only the administrator accounts"

## What it checks

- **Known vulnerabilities** of plugins and themes, from the latest Wordfence scan
- **Versions** of WordPress, PHP, plugins and themes, and available updates
- **Security configuration**: HTTPS, SSL certificate, security headers, debug mode
- **Administrator accounts**: the list, new ones, weak passwords and suspicious accounts

Every result is Pass, Warning, Fail or Not verified. Not verified means unknown, never safe.

## For maintainers

- A new check needs only a file in `checks/` of the WordPress plugin. Claude gets the list of checks from the website.
- Raise `version` in `plugins/isadora-health-check/.claude-plugin/plugin.json` with every change to the skill.
- Don't put names or addresses of client websites in the skill's rules, and never put keys in this repository.
