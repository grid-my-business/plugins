---
name: getting-started
description: 'Connects the user to Grid My Business and shows the workspaces and businesses in the account. Use when the user asks to get started with Grid My Business, to sign in, or which businesses they have.'
---

# Get started with Grid My Business

1. If no Grid My Business tool is available, tell the user to connect the Grid My Business connector and sign in.
2. Call `list_workspaces` and show the workspace names.
3. Call `list_business_profiles` with the chosen `workspaceId` and show the businesses in a table: name, address, rating and average position.
4. Ask which business the user wants to look at.

All tools are read-only.
