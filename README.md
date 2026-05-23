# 14. Alternative Code Hosting Platforms (Non-GitHub)

## Classification
- **Category:** Code Hosting Platforms
- **Purpose:** Git repository hosting outside GitHub ecosystem

---

## 14A. Codeberg.org (Germany, Non-Profit)

**URL:** https://codeberg.org
**Software:** Forgejo (community fork of Gitea)
**Founded:** ~2019
**Hosted by:** Codeberg e.V. (German non-profit)

### Key Features
- **Non-profit governance** -- not driven by investor demands
- **No tracking, no third-party cookies, no advertising**
- **Hosted in Germany** (EU data sovereignty)
- **100,000+ repositories**
- CI/CD via Codeberg CI (Woodpecker)
- Codeberg Pages for static site hosting
- Container registry
- Built on Forgejo (open-source, community-governed)

### Limitations
- Smaller ecosystem than GitHub (fewer integrations, smaller community)
- No Copilot or GitHub Actions equivalent
- Repository size soft limit: 750 MiB

### Best For
- Projects prioritizing open-source values and EU data sovereignty
- Developers who want non-profit, community-controlled infrastructure

---

## 14B. SourceHut (sr.ht) -- "The Hacker's Forge"

**URL:** https://sourcehut.org
**Software:** Custom (Drew DeVault)
**Founded:** ~2018

### Key Features
- **Minimal, fast, no JavaScript** web UI
- **Git + Mercurial** support (rare!)
- Powerful CI (fully virtualized, Linux + BSD)
- Mailing list-based patch review
- Ticket tracking (actionable tasks only)
- Hosted IRC bouncer
- PGP-encrypted email notifications
- `hut` CLI for full data export
- `paste.sr.ht` for ad-hoc code sharing

### Philosophy
- "Small internet" protocols
- No user tracking
- Favor email-based workflows over web UI

### Best For
- Developers who prefer email-based collaboration
- Minimalist workflow enthusiasts
- Projects that need both Git and Mercurial

---

## 14C. GitGud.io

**URL:** https://gitgud.io
**Software:** GitLab CE
**Founded:** October 2014

### Key Features
- **Free private repos** (unlimited)
- **Free CI/CD** with GitLab CI Runner
- **No repository size limit**
- **No tracking**
- Container registry
- Static site pages
- Direct admin support
- Self-hosted GitLab under the hood

### Comparison

| Feature | GitGud | GitHub | GitLab.com | Codeberg | Bitbucket |
|---------|--------|--------|------------|----------|-----------|
| Free Private Repos | Unlimited | Unlimited | Unlimited | Unlimited | Unlimited |
| Free CI/CD | Unlimited | 2000 min/mo | 400 min/mo | Woodpecker | 50 min/mo |
| Repo Size Limit | None | 5GB | 10GB | 750 MiB | 2GB |
| No Tracking | Yes | No | No | Yes | No |

---

## 14D. GitForge -- Programmable Git Hosting

**URL:** https://git-forge.dev
**Software:** Custom

### Key Features
- **Full Git Smart HTTP protocol** (V1 + V2)
- **Native Git LFS** with no per-GB bandwidth fees
- **Programmable API** -- every Git operation is an API call
- **MCP server** -- AI agents use Git natively
- **Bring Your Own Storage** -- connect S3-compatible bucket
- SDKs for TypeScript, Python, and Go
- Ephemeral branches with TTL
- Webhooks with HMAC signing

### Use Cases
- Teams needing Git as infrastructure
- Binary asset workflows (Unreal, Unity)
- AI agent integration with Git

---

## 14E. Tangled -- Social Coding Reimagined

**URL:** https://tangled.org
**Software:** Custom (open source monorepo)
**Status:** Active development

### Key Features
- **Stacked PRs** with Jujutsu-native support
- **Nix-powered CI**
- **AT Protocol federation** -- submit PRs across servers
- Self-hostable ("knots")
- Round-based code reviews
- MicroVM-based runners (coming soon)

### Philosophy
- Developer ownership of code
- Self-governing communities
- AT Protocol identity (Bluesky account compatible)

---

## 14F. Self-Hosted: Gitea & Gogs

| Platform | Stars | Language | License |
|----------|-------|----------|---------|
| Gitea | 55,856 | Go | MIT |
| Gogs | 47,498 | Go | MIT |

Both are painless self-hosted Git services that run on any platform (Linux, macOS, Windows, ARM). Gitea is the more actively developed fork of Gogs.

### Gitea Features
- CI/CD with Actions-compatible runners
- Package registry (npm, Maven, PyPI, Docker, etc.)
- Issue tracking, PRs, wikis
- OAuth, LDAP, SMTP auth
- 31+ languages
- Can be deployed to: Docker, Cloudron, YunoHost
