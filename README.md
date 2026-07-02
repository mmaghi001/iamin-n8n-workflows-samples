# iamin n8n workflow samples

Sanitized n8n workflow JSON files from [iamin.digital](https://iamin.digital/) production stacks. Credentials, webhook IDs, and internal URLs are stripped or replaced with placeholders.

**Author:** Frank Vidal · [iamin.digital](https://iamin.digital/)  
**Use case:** French SMB automation (lead capture, CRM, follow-ups, content pipelines)

## Workflows

| File | Description | Nodes |
|------|-------------|-------|
| [wf05-lead-capture-crm-claude.json](workflows/wf05-lead-capture-crm-claude.json) | Tally form → Claude qualification → Google Sheets → Gmail follow-up | 13 |

Also on [n8n Creator Hub](https://n8n.io/creators/iamin-digital) (human review in progress).

## Import

1. Open your n8n instance → **Workflows** → **Import from file**
2. Replace placeholders: `YOUR_GOOGLE_SHEET_ID`, API keys in credential manager
3. Test with sample payload before activating

## More workflows

The ebook [L'IA qui tourne vraiment](https://iamin.digital/product/guide-ia-qui-tourne/) includes 12 importable workflows (site version vs Kindle text only).

## License

Workflow structure © iamin.digital. Use and adapt for your own automation. No warranty.

## Links

- Glossaire IA français: https://iamin.digital/glossaire/
- Stack article (n8n, Claude, Brevo): https://iamin.digital/2026/05/31/stack-ia-reelle-n8n-claude-fal/
- Newsletter: https://iamin.digital/newsletter/
