# Instagram Content Agent

**AI automation · Python, TypeScript, Cloudflare Workers, Claude, Instagram Graph API**

[Showcase repository](https://github.com/DadoCode/instagram-content-agent) · [Back to DadoCode](https://github.com/DadoCode)

## The problem

Producing a steady stream of marketing content for a business invites three failures: repeated topics, inconsistent quality, and unsupported claims.

## What it does

An agent runs every week. It plans the posts, takes its facts only from recorded sources, renders the designs, measures every slide for visual problems, and delivers drafts to a private review app. A person approves. Approved posts are published on schedule.

```mermaid
flowchart LR
    A["Weekly AI agent"] --> B["Plan and research"]
    B --> C["Design and render"]
    C --> D["Automatic visual inspection"]
    D -->|passes| E[("Review studio")]
    D -->|fails| F["Repair or hold back"]
    F --> C
    E --> G{"Owner decision"}
    G -->|approve and schedule| H["Publisher"]
    G -->|request changes| C
    G -->|reject| I["Archived"]
    H --> J["Instagram Graph API"]
```

## Sample output

![Myth or fact carousel](https://raw.githubusercontent.com/DadoCode/instagram-content-agent/main/images/carousel-myth-or-fact.png)

![Review studio](https://raw.githubusercontent.com/DadoCode/instagram-content-agent/main/images/studio-review-and-approve.png)

## Design principle

**Generative AI proposes; structured rules validate; a person decides.**

- Every number, date and rule must trace to a recorded source. A claim that cannot be verified blocks approval.
- Quality is measured on the rendered pixels, not assumed from the code that produced them.
- The agent can only deliver drafts. It cannot approve or publish.
- Approval is tied to an exact version, and every action is logged.

## Current status

In production, running weekly against a real Instagram Business account. Publishing is always human-approved. It is not an autonomous publishing service.

## Disclosure

This case study describes behaviour and architecture without publishing the private implementation, credentials or any client data. The samples above use a placeholder brand.
