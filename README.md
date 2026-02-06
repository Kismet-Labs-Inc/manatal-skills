# Manatal API Skill for Claude Code

A Claude Code skill that enables interaction with [Manatal's](https://www.manatal.com/) applicant tracking system API for managing candidates, jobs, matches, contacts, and organizations.

## Prerequisites

- [Claude Code](https://claude.ai/code) installed
- A Manatal API key (available from your Manatal account settings)

## Installation

### Option A: Symlink (recommended for development)

```bash
mkdir -p ~/.claude/skills
ln -s "$(pwd)" ~/.claude/skills/manatal-api
```

This keeps the skill linked to your working copy so edits take effect immediately.

### Option B: Copy

```bash
mkdir -p ~/.claude/skills/manatal-api
cp SKILL.md ~/.claude/skills/manatal-api/
```

## Configuration

Set your Manatal API key as an environment variable. Add this to your shell profile (`~/.bashrc`, `~/.zshrc`, etc.):

```bash
export MANATAL_API_KEY="your-api-key-here"
```

Then reload your shell or run `source ~/.zshrc` (or equivalent).

## Usage

Once the skill is active, you can ask Claude things like:

- "List all open jobs in Manatal"
- "Create a new candidate with name John Doe and email john@example.com"
- "Show me the matches for job 12345"
- "Search for candidates with Python experience"
- "Update the status of candidate 67890"

The skill provides Claude with the full Manatal API reference so it can construct the correct API calls on your behalf.

## Verification

To confirm the skill loaded correctly, start a Claude Code session and check that `manatal-api` appears in the available skills. You can also ask Claude to "list candidates" and verify it uses the Manatal API endpoints.

## API Resources

The skill covers these Manatal API resources:

| Resource | Operations |
|----------|-----------|
| Candidates | List, Create, Get, Update, Delete |
| Jobs | List, Create, Get, Update, Delete |
| Matches | List, Create, Get, Update, Delete |
| Contacts | List, Create, Get, Update, Delete |
| Organizations | List, Create, Get, Update, Delete |

Base URL: `https://api.manatal.com/open/v3/`
