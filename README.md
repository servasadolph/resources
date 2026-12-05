# Open Resources

Guides, configuration files, scripts, templates, and slides shared openly for students, lab members, and anyone learning practical research computing.

The companion catalog is displayed on the portfolio website:

<https://servasadolph.github.io/resources/>

Everything in this repository should be safe to read, reuse, adapt, and fork.

## Guides

- [Local Computer Setup Guide](guides/local-machine-setup/README.md) — setup for Windows, macOS, and Ubuntu computers.
- [Lab GPU Server Guide](guides/lab-gpu-server/README.md) — server users and administration. This guide is being sanitized before publication.

## Where is each resource used?

- **Local computer** — your own PC or laptop, where you install tools and connect to a server.
- **Server** — a remote Linux machine where code, data, environments, and GPU jobs run.
- **Admin** — material for the person who manages accounts, permissions, software, or storage.

## Repository structure

```text
resources/
├── catalog/       # Resource metadata used by the portfolio website
├── configs/       # Safe configuration examples
├── guides/        # Longer guides and tutorials
├── scripts/       # Reusable scripts
├── templates/     # Student and project templates
└── slides/        # Public slide decks exported as PDF
```

Resources are organized by purpose and should include clear labels such as Local, Server, or Admin. Large files, private material, real datasets, and sensitive university information do not belong here.

## Safety rules

Never publish:

- real server IP addresses or private hostnames;
- passwords, API keys, private keys, or account credentials;
- student IDs, student lists, or other people’s usernames;
- internal paths, private datasets, Excel files, or original PPTX files;
- screenshots containing real accounts, IP addresses, IDs, or passwords.

Use placeholders instead, for example:

```text
<SERVER_IP>
<ADMIN_USER>
<STUDENT_ID>
<PASSWORD>
```

If a file comes from a real laboratory system, review and sanitize it before adding it. When unsure, do not publish it until it has been checked.

## Licensing

- Text, guides, and slides: **CC BY 4.0** unless a resource says otherwise.
- Code, scripts, and configuration examples: **MIT** unless a resource says otherwise.

Please keep the original attribution and license information when reusing a resource.

## Adding a resource

1. Put the file in the matching folder.
2. Remove real or private information and replace it with placeholders.
3. Add a metadata entry in `catalog/resources.yml`.
4. Check that the resource is small enough and safe to publish.
5. Explain what changed in the pull request or commit message.

The portfolio website will link to published resources after their metadata and public URLs have been reviewed.

## Current status

This repository is being prepared as the source for the public Resources hub. The Local Computer Guide is available. The Lab Server Guide remains a safe placeholder until its real infrastructure and credential details are fully sanitized.
