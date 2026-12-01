---
title: Ahrefs DR4 and startup directories: the median went from 42 to 35 by December 1
description: We measured 372 startup, SaaS and AI directories on Ahrefs' DR3, on the November DR4 preview and on DR4 again on December 1. The preview looked like a crash for launch boards. The December readings are much milder.
h1: What Ahrefs DR4 did to startup directories
date: 2026-11-06
updated: 2026-12-01
hubs: dofollow, free-dofollow, launch-sites
---

On November 5, Ahrefs published a preview of DR4, a new Domain Rating model. It replaced the previous one, DR3, on December 1, 2026. Two things change:

1. **Subdomains get their own rating.** Before, `tools.example.org` had the same DR as `example.org`. Now it's rated on its own links.
2. **Fewer sites count.** The pool of domains whose links affect DR is about half what it was, around 132 million. Links from sites outside that pool stop adding to anyone's DR.

We track 514 directories and had DR3 readings for 372 of them. We measured all of them on the DR4 preview the day after the announcement, and again on December 1, the day DR4 was due to replace DR3. The two DR4 readings are far apart, so this post shows all three. Ahrefs may still be adjusting the model, and we'll keep measuring.

## The short version

| | DR3 | DR4 preview (Nov 6) | DR4 (Dec 1) |
|---|---|---|---|
| Median DR | 42.5 | 23 | 35 |
| Directories with DR 50 or more | 152 | 67 | 124 |
| Directories with DR 70 or more | 59 | 28 | 46 |
| Directories under DR 10 | 55 | 139 | 87 |
| Followed, indexed links with DR 50 or more | 84 | 31 | 63 |

On December 1, 291 of the 372 directories went down from DR3, but only 26 of them by 20 points or more. On the preview it was 150. 28 stayed the same and 53 went up.

If you read our first version of this post, or anyone else's preview numbers: most of the drop they showed isn't there in the December readings.

## Launch boards fell hardest in the preview, then mostly recovered

| Kind (median DR) | Count | DR3 | DR4 preview | DR4 |
|---|---|---|---|---|
| Listing directories | 266 | 40.5 | 26 | 34 |
| Launch boards | 95 | 44 | 11 | 36 |
| MCP registries | 8 | 59 | 40 | 43 |

A launch board ranks new products by day or week. In the preview their median fell from 44 to 11, further than any other kind of directory. On December 1 they were 8 points under DR3, about the same as plain listing directories.

Some examples:

| Directory | DR3 | DR4 preview | DR4 |
|---|---|---|---|
| [Product Watch](/directories/productwatch/) | 72 | 20 | 39 |
| [KittyLaunch](/directories/kittylaunch/) | 65 | 27 | 61 |
| [LaunchClash](/directories/launchclash/) | 51 | 5 | 48 |
| [ScrollLaunch](/directories/scrolllaunch/) | 73 | 30 | 70 |
| [NoonLaunch](/directories/noonlaunch/) | 56 | 5 | 49 |
| [LetsLaunch](/directories/letslaunch/) | 51 | 1 | 46 |
| [LaunchAF](/directories/launchaf/) | 52 | 0 | 47 |

The biggest board didn't move: [Product Hunt](/directories/product-hunt/) is 92. [TinyLaunch](/directories/tinylaunch/) dropped to 52 in the preview and is back at 72 (74 on DR3); [Microlaunch](/directories/microlaunch/) went from 64 to 49 in the preview and 54 now.

## The big sites barely moved

Of the 15 directories that had DR 80 or more, 12 lost fewer than 10 points: [SourceForge](/directories/sourceforge/) 93 to 92, [Indie Hackers](/directories/indiehackers/) 82 to 80, [AlternativeTo](/directories/alternativeto/) 81 to 81. [SaaSHub](/directories/saashub/) went from 80 to 81 and [TrustRadius](/directories/trustradius/) from 85 to 86.

In the preview the middle moved most: directories that started between 50 and 70 fell from a median of 59 to 34, those at 70 or more from 76 to 60. On December 1 both groups were 4 points down: 59 to 55 and 76 to 72.

## Subdomains are rated on their own

Twelve of our directories live on a subdomain. Under DR3 they borrowed the main domain's rating:

| Directory | DR3 | DR4 preview | DR4 |
|---|---|---|---|
| [OpenResources](/directories/openresources/) (tools.us.org) | 87 | 49 | 67 |
| [Official MCP Registry](/directories/official-mcp-registry/) (registry.modelcontextprotocol.io) | 91 | 69 | 71 |
| [Launch Llama](/directories/launchllama/) (tools.launchllama.co) | 73 | 30 | 69 |
| [We Are Founders](/directories/we-are-founders/) (directory.wearefounders.uk) | 48 | 0 | 31 |
| [Developers Digest MCP](/directories/developers-digest-mcp/) (mcp.developersdigest.tech) | 56 | 0 | 0 |

A subdomain can now even outrank its own main domain: tools.launchllama.co is 69, launchllama.co is 31. OpenResources was the strongest free, dofollow directory in our [link study](/blog/directory-link-study/) at 87; it's 67 on DR4, and it closed its submission form in November.

[Docker MCP Catalog](/directories/docker-mcp-catalog/) (hub.docker.com) is the other way round: DR 91 on its own.

## The strongest free, followed links on DR4

These serve a followed link on the listings we read, their listing pages are indexed, and they have a free listing:

| Directory | DR4 | DR3 | Good for |
|---|---|---|---|
| [Docker MCP Catalog](/directories/docker-mcp-catalog/) | 91 | - | MCP servers |
| [Cursor Marketplace](/directories/cursor-marketplace/) | 86 | - | Cursor plugins |
| [TrustRadius](/directories/trustradius/) | 86 | 85 | B2B software with reviews |
| [StackShare](/directories/stackshare/) | 79 | - | Developer tools |
| [Website Rating](/directories/website-rating/) | 79 | 74 | Any website |
| [PeerPush](/directories/peerpush/) | 76 | 77 | Startups, SaaS and AI tools |
| [There's An AI For That](/directories/theresanaiforthat/) | 75 | 77 | AI tools |
| [Smithery](/directories/smithery/) | 72 | - | MCP servers |
| [TinyLaunch](/directories/tinylaunch/) | 72 | 74 | Launches |
| [Spotsaas](/directories/spotsaas/) | 70 | 66 | SaaS |

A dash means we added the directory after our last DR3 run.

Most of these are places where your product would be listed anyway because it belongs there: developer platforms, review sites, category directories with real visitors. Only one is a launch board. All are in the [free and dofollow list](/directories/free-dofollow/), which is sorted by DR4.

## What this means if you're submitting

- **Don't act on preview numbers.** The November preview cut launch boards to a median of 11; on December 1 they were at 36. If you dropped directories from your list because of the preview, look again.
- **Your own DR probably moved on December 1.** Compare DR4 to DR4, not to your old DR3 numbers. dirpush keeps the two apart for that reason.
- **Fewer directories, chosen better.** The case for submitting to 300 launch boards was already weak, and most directories still lost some DR. Twenty directories in your category, with real visitors and followed links, are worth more.
- **DR was always Ahrefs' estimate.** Google doesn't use it. Ahrefs says DR4 matches Google rankings better than DR3 did; we haven't tested that. The link type and whether listing pages are indexed matter more than any third-party score, and you can see both on every [directory page](/directories/).

## How we measured

On November 6, 2026 we asked Ahrefs' free Domain Rating API for every directory in our registry, once with the DR3 model and once with the DR4 preview. On December 1, 2026 we asked again for DR4. 372 directories have all three readings; 135 more only have DR4 readings, mostly ones we added recently. Lists hosted on GitHub are left out because they'd only show GitHub's rating. Link types and `noindex` come from our own reading of real listing pages between September 27 and November 3. Every number here is on the directory's page, and the [dirpush](/directory-submission/) registry is open source.
