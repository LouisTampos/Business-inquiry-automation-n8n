# Setup and Operations Guide

## 1. Project Environment

This project uses a locally hosted n8n environment running through Docker.

### Requirements
- Docker Desktop
- n8n running in a Docker container
- Web browser
- GitHub account
- GitHub Desktop

## 2. Accessing n8n

1. Open Docker Desktop.
2. Locate the n8n container.
3. Start the container if it is not running.
4. Open a web browser.
5. Navigate to the locally configured n8n address.

The n8n interface is used to create, configure, execute, and manage workflows.

## 3. Starting and Stopping n8n

### Starting
1. Open Docker Desktop.
2. Find the n8n container.
3. Click Start.
4. Wait until the container is running.
5. Open the n8n interface in your browser.

### Stopping
1. Open Docker Desktop.
2. Locate the n8n container.
3. Click Stop.
4. Confirm that the container is no longer running.

Avoid deleting the container or its persistent storage when you only intend to stop n8n.

## 4. Workflow Management

Workflows will be created and managed through the n8n interface.

Before making significant workflow changes:
- Review the existing workflow.
- Avoid modifying a working version without a reason.
- Test changes before relying on them.
- Export important workflow versions.

## 5. Workflow Export and Backup

Workflow exports will be stored in the repository's `workflow-exports/` directory.

Backup procedure:
1. Open the workflow in n8n.
2. Use the workflow export option.
3. Export the workflow as JSON.
4. Save the exported file in `workflow-exports/`.
5. Review the exported file before committing it to GitHub.

Important:
- Never publish API keys, passwords, or access tokens.
- Do not include real customer information in workflow exports.
- Keep credentials separate from exported workflow files.

## 6. Project Version Control

GitHub Desktop will be used to track project documentation, workflow exports, test data, and other project assets.

Before committing:
1. Review all changed files.
2. Check for sensitive information.
3. Use a clear commit summary.
4. Commit the changes.
5. Push the commit to GitHub.

## 7. Security and Privacy

The project must follow these security practices:

- Never hardcode credentials into workflow nodes.
- Use n8n credential management where appropriate.
- Use synthetic data for testing.
- Remove sensitive information from screenshots.
- Never upload passwords, API keys, or private customer records to GitHub.

## 8. Known Limitations

- The current environment is locally hosted through Docker.
- n8n availability depends on the local computer and Docker container.
- External access and production deployment are not included in the initial setup.
- Workflow reliability and error handling must be tested before business use.
- Backups must be maintained to reduce the risk of data loss.

## 9. Maintenance Checklist

- [ ] Confirm Docker is running.
- [ ] Confirm the n8n container is operational.
- [ ] Test important workflows after changes.
- [ ] Export updated workflow versions.
- [ ] Review GitHub changes before committing.
- [ ] Check that no sensitive information is included.

## 10. Documentation Status

This document describes the initial local development and operating procedures. Configuration-specific details will be updated as the project environment and automation are developed.
