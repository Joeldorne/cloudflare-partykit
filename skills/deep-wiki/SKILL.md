---
name: deep-wiki
description: Investigate and explain GitHub repositories using the Devin DeepWiki MCP. Use this skill whenever a user provides a GitHub repository URL or owner/repo, asks how a repository works, wants architecture or code-flow explanations, needs repository-specific implementation guidance, or asks to compare repositories. Prefer DeepWiki's repository-grounded answers over memory, and clearly separate facts grounded in the repository from inferences.
---

# DeepWiki Research

Use the Devin DeepWiki MCP to answer questions about GitHub repositories without modifying the repository. DeepWiki is a read-only research source: it can explain repository structure and behavior, but it cannot edit files, create branches, or manage issues and pull requests.

## Repository Input

Normalize repository references before calling DeepWiki:

- `https://github.com/cloudflare/partykit` becomes `cloudflare/partykit`.
- Remove a trailing slash, `.git`, `/tree/<branch>`, `/blob/<ref>/<path>`, and URL fragments when present.
- Preserve the owner and repository name exactly enough to identify the GitHub repository.
- If the input is not a GitHub URL or an `owner/repo` reference, ask for the repository location before researching.

## Choose The Operation

Use the smallest operation that answers the request:

1. Use `deepwiki_read_wiki_structure` when the user asks what documentation exists, the request is broad and exploratory, or you need to discover useful topic names.
2. Use `deepwiki_read_wiki_contents` when the user wants the repository's generated documentation or a broad architecture overview.
3. Use `deepwiki_ask_question` for a focused question about architecture, execution flow, a package, an API, configuration, tests, or differences between repositories.

For a broad question such as “How does this work?”, ask DeepWiki for the overall architecture, major packages, runtime/request flow, and developer usage. If the answer is still too general, follow up with a focused question about the relevant subsystem rather than guessing.

## Question Construction

Make questions specific enough to produce useful repository-grounded answers. Include the desired dimensions when relevant:

- architecture and package boundaries
- request, event, or data flow
- important entry points and extension points
- configuration and deployment
- persistence, state, and failure behavior
- testing and local development
- a particular file, symbol, package, or feature

For comparisons, name both repositories and ask for the same dimensions for each. Use one DeepWiki call when the repositories need to be compared directly; otherwise research each repository separately.

## Answering Rules

- State which repository or repositories were researched.
- Explain the main mechanism first, then the important components and flow.
- Prefer concrete names from the repository, such as packages, classes, functions, routes, and configuration files.
- Distinguish repository evidence from reasonable interpretation. Do not present an inferred detail as a verified implementation fact.
- Include links returned by DeepWiki when available.
- Do not claim that DeepWiki ran code, inspected unindexed files, or verified behavior unless the tool result explicitly supports that claim.
- If DeepWiki returns suggested wiki topics, use them to offer useful follow-up directions only when they are relevant.
- If the repository is private, unavailable, or the result lacks enough detail, say so and ask for a narrower question or relevant source files.

## Output Shape

For an architecture or “how does this work?” question, use this structure when it fits:

1. **Core idea**: one short paragraph describing the repository's purpose and central design.
2. **Main components**: concise bullets naming the important packages or modules.
3. **Runtime or data flow**: numbered steps from input to output.
4. **Developer workflow**: how a contributor or user configures, runs, tests, or deploys it.
5. **Important caveats**: persistence, security, limits, lifecycle, or version-specific concerns grounded in the result.

For a focused question, answer directly and omit sections that do not help. Keep the response proportional to the question; do not dump the entire wiki when the user asks about one symbol.

## Tool Calls

Use these DeepWiki MCP operations with the normalized `owner/repo` value:

- `deepwiki_read_wiki_structure(repoName)`
- `deepwiki_read_wiki_contents(repoName)`
- `deepwiki_ask_question(repoName, question)`

Do not substitute shell commands, generic web search, or unauthenticated source browsing when DeepWiki is available and the task is repository explanation. Use local repository tools only when the user asks to inspect or change the local checkout, or when DeepWiki explicitly lacks the required source detail.
