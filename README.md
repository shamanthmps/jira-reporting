# Reusable Workflows Repository

This repository stores reusable workflows, automation scripts, and templates for common tasks and processes.

## Repository Structure

```
work-flows/
├── workflows/          # Organized workflow documentation
│   ├── jira/          # Jira-related workflows
│   │   └── sprint-capacity/  # Sprint capacity reporting workflow
│   ├── power-automate/  # Power Automate workflows (coming soon)
│   └── ai-agents/      # AI agent workflows (coming soon)
├── templates/          # Reusable templates
│   ├── README-template.md     # Template for documenting new workflows
│   └── handover-template.md   # Template for workflow handovers
├── docs/               # Additional documentation
└── assets/             # Supporting files (images, diagrams, etc.)
```

## Available Workflows

### Jira Workflows
- **[Sprint Capacity Overview](workflows/jira/sprint-capacity/)** - Real-time sprint capacity reporting grouped by assignee

### Power Automate Workflows
- **[Monthly CATS Reminder](workflows/power-automate/monthly-cats-reminder/)** - Automated monthly email reminder for CATS recording updates
- - **[Daily Birthday Check](workflows/power-automate/daily-birthday-check/)** - Automated daily birthday wishes in Microsoft Teams
### AI Agent Workflows
*Coming soon*

## Contributing New Workflows

When adding a new workflow to this repository:

1. Create a folder under the appropriate category in `workflows/`
2. Use the [README template](templates/README-template.md) to document your workflow
3. Include all necessary configuration files and screenshots
4. Update this README to list the new workflow

## Templates

This repository includes templates to help maintain consistency:

- **[Workflow README Template](templates/README-template.md)** - Use this when creating documentation for a new workflow
- **[Handover Template](templates/handover-template.md)** - Use this when transferring ownership of a workflow

## Best Practices

- Keep workflows well-documented with clear prerequisites
- Include screenshots or diagrams where helpful
- Maintain version history for significant changes
- Test workflows before committing
- Use descriptive folder and file names

## Questions or Issues?

If you have questions about any workflow or need help:
1. Check the workflow's README file first
2. Review the templates for guidance
3. Reach out to the workflow owner listed in the documentation
