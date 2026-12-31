# Security

## What a listing means

We read selected files of each project at one commit: install files, scripts, workflows, agent instructions and a sample of the source code. We did not run the project unless its entry says so.

A listing is **not** a security certification. Static review misses things, most large projects are only partly covered, and a project can change after the review.

## Before you use a resource

1. Compare the current commit with the commit in the entry.
2. Read the install scripts and any `SKILL.md`, hooks or MCP configuration yourself. Agent instructions can act with your permissions.
3. Try it first in a container or virtual machine without secrets or personal files.
4. Give API keys the smallest scope possible.
5. Check the license for your use.

## Report a problem

If a listed project looks malicious or compromised, open a private report through the **Security** tab of this repository. Please do not post exploit details in a public issue. The entry is removed while we check.

For a vulnerability in a listed project, contact its author first.
