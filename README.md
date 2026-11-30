# Awesome CMS & AI

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[日本語版はこちら / Japanese](README.ja.md)

A curated list of open-source **content management systems (CMS)** and the tools to drive them from **AI and MCP** — headless CMS, website CMS, Git-based / flat-file CMS, plus official and community MCP servers and MCP building blocks.

**Discovery list only** — not a ranking. Check each project's license (open source / open core / commercial). ⭐ badges show live GitHub star counts (via shields.io); release badges show the date of the latest GitHub release (YYYY/MM/DD, as of the last refresh); last-commit badges show live commit activity (via shields.io).

## Contents

- [Headless CMS](#headless-cms)
- [Website & publishing CMS](#website--publishing-cms)
- [Git-based & flat-file CMS](#git-based--flat-file-cms)
- [AI & MCP: official CMS integrations](#ai--mcp-official-cms-integrations)
- [AI & MCP: community MCP servers for CMS](#ai--mcp-community-mcp-servers-for-cms)
- [AI & MCP: building blocks](#ai--mcp-building-blocks)
- [Archived / deprecated](#archived--deprecated)
- [Related lists](#related-lists)
- [Contributing](#contributing)
- [shvyac's awesome lists](#shvyacs-awesome-lists)

---

## Headless CMS

Content via REST / GraphQL APIs; bring your own front end.

- [Strapi](https://strapi.io/) ![GitHub stars](https://img.shields.io/github/stars/strapi/strapi?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F04-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/strapi/strapi?style=flat) - The leading open-source headless CMS (MIT), 100% JavaScript / TypeScript; official Strapi MCP server is now GA. ([GitHub](https://github.com/strapi/strapi))
- [Payload](https://payloadcms.com/) ![GitHub stars](https://img.shields.io/github/stars/payloadcms/payload?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F04-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/payloadcms/payload?style=flat) - Open-source, fullstack Next.js framework: TypeScript backend and admin panel, usable as a headless CMS. ([GitHub](https://github.com/payloadcms/payload))
- [Directus](https://directus.com/) ![GitHub stars](https://img.shields.io/github/stars/directus/directus?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F04-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/directus/directus?style=flat) - Turns any SQL database into a headless CMS with instant REST / GraphQL APIs and an admin app. ([GitHub](https://github.com/directus/directus))
- [Keystone](https://keystonejs.com/) ![GitHub stars](https://img.shields.io/github/stars/keystonejs/keystone?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F03-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/keystonejs/keystone?style=flat) - Headless CMS for Node.js built with GraphQL and React (by Thinkmill). ([GitHub](https://github.com/keystonejs/keystone))
- [Builder.io](https://www.builder.io/) ![GitHub stars](https://img.shields.io/github/stars/BuilderIO/builder?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F20-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/BuilderIO/builder?style=flat) - Visual, drag-and-drop headless CMS and page builder for React, Vue, Svelte, Qwik, and more; now positioned around AI agents. ([GitHub](https://github.com/BuilderIO/builder))
- [Webiny](https://www.webiny.com/) ![GitHub stars](https://img.shields.io/github/stars/webiny/webiny-js?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F28-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/webiny/webiny-js?style=flat) - Self-hosted serverless CMS on AWS (Lambda, DynamoDB, S3) with multi-tenancy and a built-in MCP server ("AI-programmable CMS"). ([GitHub](https://github.com/webiny/webiny-js))
- [Sanity Studio](https://www.sanity.io/) ![GitHub stars](https://img.shields.io/github/stars/sanity-io/sanity?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F03-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/sanity-io/sanity?style=flat) - Open-source, React-based editing studio for the hosted Sanity Content Lake ("Content Operating System"). ([GitHub](https://github.com/sanity-io/sanity))
- [Squidex](https://squidex.io/) ![GitHub stars](https://img.shields.io/github/stars/Squidex/squidex?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F09%2F28-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/Squidex/squidex?style=flat) - Open-source (MIT) .NET headless CMS and content hub; supports MongoDB, PostgreSQL, MySQL, and SQL Server. ([GitHub](https://github.com/Squidex/squidex))
- [CrafterCMS](https://craftercms.com/) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/craftersoftware/craftercms?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/craftersoftware/craftercms?style=flat) - Git-based, headless-first enterprise CMS (Java); CrafterCMS AI adds agentic authoring and an MCP plugin. ([GitHub](https://github.com/craftersoftware/craftercms))

---

## Website & publishing CMS

Traditional CMSs that manage and render the site.

- [WordPress](https://wordpress.org/) ![GitHub stars](https://img.shields.io/github/stars/WordPress/WordPress?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/WordPress/WordPress?style=flat) - The world's most-used CMS (GitHub repo is a read-only SVN mirror; contribute via wordpress-develop). ([GitHub](https://github.com/WordPress/WordPress))
- [Ghost](https://ghost.org/) ![GitHub stars](https://img.shields.io/github/stars/TryGhost/Ghost?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F04-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/TryGhost/Ghost?style=flat) - Open-source publishing platform for blogs, memberships, subscriptions, and newsletters (Ghost 6). ([GitHub](https://github.com/TryGhost/Ghost))
- [EmDash](https://emdashcms.com/) ![GitHub stars](https://img.shields.io/github/stars/emdash-cms/emdash?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F29-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/emdash-cms/emdash?style=flat) - Full-stack TypeScript CMS built on Astro, pitched as the "spiritual successor to WordPress"; started at Cloudflare, MIT-licensed, 1.0 released Sep 2026. ([GitHub](https://github.com/emdash-cms/emdash))
- [Wagtail](https://wagtail.org/) ![GitHub stars](https://img.shields.io/github/stars/wagtail/wagtail?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F02-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/wagtail/wagtail?style=flat) - Django CMS focused on flexibility and editor experience (by Torchbox). ([GitHub](https://github.com/wagtail/wagtail))
- [Halo](https://www.halo.run/) ![GitHub stars](https://img.shields.io/github/stars/halo-dev/halo?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F02-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/halo-dev/halo?style=flat) - Java-based site builder for blogs, knowledge bases, company sites, and shops (popular in China). ([GitHub](https://github.com/halo-dev/halo))
- [django CMS](https://www.django-cms.org/) ![GitHub stars](https://img.shields.io/github/stars/django-cms/django-cms?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F09%2F23-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/django-cms/django-cms?style=flat) - Enterprise-friendly, BSD-licensed CMS for Django. ([GitHub](https://github.com/django-cms/django-cms))
- [Drupal](https://new.drupal.org/) ![GitHub stars](https://img.shields.io/github/stars/drupal/drupal?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/drupal/drupal?style=flat) - Enterprise / public-sector CMS; now ships Drupal CMS and Drupal AI (GitHub repo is a mirror). ([GitHub](https://github.com/drupal/drupal))
- [Joomla](https://www.joomla.org/) ![GitHub stars](https://img.shields.io/github/stars/joomla/joomla-cms?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F13-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/joomla/joomla-cms?style=flat) - Long-standing PHP CMS with built-in multilingual support (Joomla 6). ([GitHub](https://github.com/joomla/joomla-cms))
- [Orchard Core](https://orchardcore.net/) ![GitHub stars](https://img.shields.io/github/stars/OrchardCMS/OrchardCore?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F07%2F09-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/OrchardCMS/OrchardCore?style=flat) - Modular, multi-tenant CMS and application framework on ASP.NET Core (.NET Foundation). ([GitHub](https://github.com/OrchardCMS/OrchardCore))
- [Umbraco](https://umbraco.com/) ![GitHub stars](https://img.shields.io/github/stars/umbraco/Umbraco-CMS?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F29-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/umbraco/Umbraco-CMS?style=flat) - Open-source ASP.NET Core CMS, now pitched as "agent-ready". ([GitHub](https://github.com/umbraco/Umbraco-CMS))
- [October CMS](https://octobercms.com/) ![GitHub stars](https://img.shields.io/github/stars/octobercms/october?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F08%2F30-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/octobercms/october?style=flat) - Laravel-based CMS (commercial license since v3). ([GitHub](https://github.com/octobercms/october))
- [Statamic](https://statamic.com/) ![GitHub stars](https://img.shields.io/github/stars/statamic/cms?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F03-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/statamic/cms?style=flat) - Laravel CMS with flat-file or database storage; free Core, paid Pro. ([GitHub](https://github.com/statamic/cms))
- [ApostropheCMS](https://apostrophecms.com/) ![GitHub stars](https://img.shields.io/github/stars/apostrophecms/apostrophe?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/apostrophecms/apostrophe?style=flat) - Node.js CMS with in-context editing plus headless APIs (MIT core). ([GitHub](https://github.com/apostrophecms/apostrophe))
- [Craft CMS](https://craftcms.com/) ![GitHub stars](https://img.shields.io/github/stars/craftcms/cms?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F03-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/craftcms/cms?style=flat) - Flexible content-modeling PHP CMS (commercial license; by Pixel & Tonic). ([GitHub](https://github.com/craftcms/cms))
- [Pimcore](https://pimcore.com/) ![GitHub stars](https://img.shields.io/github/stars/pimcore/pimcore?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F03-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/pimcore/pimcore?style=flat) - Open-core data & experience platform (PIM, MDM, DAM, CMS, commerce). ([GitHub](https://github.com/pimcore/pimcore))
- [Typecho](https://typecho.org/) ![GitHub stars](https://img.shields.io/github/stars/typecho/typecho?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F01%2F20-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/typecho/typecho?style=flat) - Lightweight PHP blogging platform. ([GitHub](https://github.com/typecho/typecho))

---

## Git-based & flat-file CMS

No database: content lives in Markdown / YAML files or your Git repo.

- [Decap CMS](https://decapcms.org/) ![GitHub stars](https://img.shields.io/github/stars/decaporg/decap-cms?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F26-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/decaporg/decap-cms?style=flat) - Git-based CMS for static site generators (formerly Netlify CMS); MIT, independent and EU-maintained. ([GitHub](https://github.com/decaporg/decap-cms))
- [Sveltia CMS](https://sveltiacms.app/) ![GitHub stars](https://img.shields.io/github/stars/sveltia/sveltia-cms?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F03-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/sveltia/sveltia-cms?style=flat) - Modern successor to Netlify / Decap CMS with better UX, i18n, and mobile support. ([GitHub](https://github.com/sveltia/sveltia-cms))
- [TinaCMS](https://tina.io/) ![GitHub stars](https://img.shields.io/github/stars/tinacms/tinacms?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F01-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/tinacms/tinacms?style=flat) - Markdown-based headless CMS with visual editing; content stays in your GitHub repo. ([GitHub](https://github.com/tinacms/tinacms))
- [Grav](https://getgrav.org/) ![GitHub stars](https://img.shields.io/github/stars/getgrav/grav?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F04-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/getgrav/grav?style=flat) - Fast flat-file CMS (PHP, Markdown, Twig); recent versions add a first-party REST API and MCP server. ([GitHub](https://github.com/getgrav/grav))
- [Kirby](https://getkirby.com/) ![GitHub stars](https://img.shields.io/github/stars/getkirby/kirby?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F26-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/getkirby/kirby?style=flat) - File-based PHP CMS with a polished panel (commercial license). ([GitHub](https://github.com/getkirby/kirby))
- [Bludit](https://www.bludit.com/) ![GitHub stars](https://img.shields.io/github/stars/bludit/bludit?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F05%2F11-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/bludit/bludit?style=flat) - Simple, fast flat-file CMS using JSON storage. ([GitHub](https://github.com/bludit/bludit))

---

## AI & MCP: official CMS integrations

Official Model Context Protocol (MCP) servers and AI plugins from CMS vendors — let Claude and other agents read and edit content.

- [WordPress MCP Adapter](https://github.com/WordPress/mcp-adapter) ![GitHub stars](https://img.shields.io/github/stars/WordPress/mcp-adapter?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F16-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/WordPress/mcp-adapter?style=flat) - Official adapter exposing WordPress core, plugin, and theme abilities (Abilities API) to MCP clients.
- [WordPress AI](https://github.com/WordPress/ai) ![GitHub stars](https://img.shields.io/github/stars/WordPress/ai?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F30-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/WordPress/ai?style=flat) - Official AI features and experiments plugin for WordPress.
- [Directus MCP](https://github.com/directus/mcp) ![GitHub stars](https://img.shields.io/github/stars/directus/mcp?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/directus/mcp?style=flat) - Official Directus content MCP server for working with your data in LLMs.
- [Contentful MCP Server](https://github.com/contentful/contentful-mcp-server) ![GitHub stars](https://img.shields.io/github/stars/contentful/contentful-mcp-server?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F02-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/contentful/contentful-mcp-server?style=flat) - Official MCP server for the Contentful Management API.
- [Webflow MCP Server](https://github.com/webflow/mcp-server) ![GitHub stars](https://img.shields.io/github/stars/webflow/mcp-server?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2025%2F09%2F17-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/webflow/mcp-server?style=flat) - Official MCP server for the Webflow Data API.
- [Umbraco CMS MCP (Dev)](https://github.com/umbraco/Umbraco-CMS-MCP-Dev) ![GitHub stars](https://img.shields.io/github/stars/umbraco/Umbraco-CMS-MCP-Dev?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F21-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/umbraco/Umbraco-CMS-MCP-Dev?style=flat) - Official Umbraco MCP server for developers working with the back office.
- [Wix MCP](https://github.com/wix/wix-mcp) ![GitHub stars](https://img.shields.io/github/stars/wix/wix-mcp?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/wix/wix-mcp?style=flat) - Official Wix MCP server.
- [MainWP MCP](https://github.com/mainwp/mainwp-mcp) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/mainwp/mainwp-mcp?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F13-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/mainwp/mainwp-mcp?style=flat) - Official MainWP MCP server for managing many WordPress sites from AI clients, with previews and approval before destructive changes.

---

## AI & MCP: community MCP servers for CMS

Third-party MCP servers — review code and permissions before connecting them to production content.

- [Ghost MCP](https://github.com/MFYDev/ghost-mcp) ![GitHub stars](https://img.shields.io/github/stars/MFYDev/ghost-mcp?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F04%2F19-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/MFYDev/ghost-mcp?style=flat) - Manage a Ghost blog (posts, members, newsletters) from Claude and other LLM clients.
- [Payload CMS MCP](https://github.com/disruption-hub/payloadcmsmcp) ![GitHub stars](https://img.shields.io/github/stars/disruption-hub/payloadcmsmcp?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/disruption-hub/payloadcmsmcp?style=flat) - MCP server for Payload CMS development and content.
- [MCP WordPress](https://github.com/docdyhr/mcp-wordpress) ![GitHub stars](https://img.shields.io/github/stars/docdyhr/mcp-wordpress?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F02-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/docdyhr/mcp-wordpress?style=flat) - MCP server for managing WordPress sites via the REST API.
- [Strapi MCP Server](https://github.com/misterboe/strapi-mcp-server) ![GitHub stars](https://img.shields.io/github/stars/misterboe/strapi-mcp-server?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F09%2F11-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/misterboe/strapi-mcp-server?style=flat) - Community MCP server for Strapi content.
- [Kirby MCP](https://github.com/bnomei/kirby-mcp) ![GitHub stars](https://img.shields.io/github/stars/bnomei/kirby-mcp?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F19-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/bnomei/kirby-mcp?style=flat) - CLI-first MCP server for Kirby CMS projects (blueprints, templates, runtime, knowledge base).
- [Elementor MCP](https://github.com/msrbuilds/elementor-mcp) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/msrbuilds/elementor-mcp?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F03-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/msrbuilds/elementor-mcp?style=flat) - WordPress plugin that exposes Elementor page building and site content to MCP clients (200+ free tools; Pro adds more).

---

## AI & MCP: building blocks

Specs, SDKs, registries, and directories for building or finding MCP servers.

- [Model Context Protocol](https://modelcontextprotocol.io/) ![GitHub stars](https://img.shields.io/github/stars/modelcontextprotocol/servers?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F28-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/modelcontextprotocol/servers?style=flat) - Official spec and docs; the linked repo holds the reference server implementations. ([GitHub](https://github.com/modelcontextprotocol/servers))
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) ![GitHub stars](https://img.shields.io/github/stars/modelcontextprotocol/python-sdk?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F02-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/modelcontextprotocol/python-sdk?style=flat) - Official Python SDK for MCP servers and clients.
- [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk) ![GitHub stars](https://img.shields.io/github/stars/modelcontextprotocol/typescript-sdk?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F23-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/modelcontextprotocol/typescript-sdk?style=flat) - Official TypeScript SDK for MCP servers and clients.
- [MCP Inspector](https://github.com/modelcontextprotocol/inspector) ![GitHub stars](https://img.shields.io/github/stars/modelcontextprotocol/inspector?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F28-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/modelcontextprotocol/inspector?style=flat) - Visual testing and debugging tool for MCP servers.
- [MCP Registry](https://github.com/modelcontextprotocol/registry) ![GitHub stars](https://img.shields.io/github/stars/modelcontextprotocol/registry?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F30-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/modelcontextprotocol/registry?style=flat) - Community-driven registry service for MCP servers.
- [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) ![GitHub stars](https://img.shields.io/github/stars/punkpeye/awesome-mcp-servers?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/punkpeye/awesome-mcp-servers?style=flat) - The largest curated list of MCP servers.

---

## Archived / deprecated

Kept for reference; no longer maintained or superseded.

- [WordPress MCP (Automattic)](https://github.com/Automattic/wordpress-mcp) ![GitHub stars](https://img.shields.io/github/stars/Automattic/wordpress-mcp?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2025%2F07%2F24-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/Automattic/wordpress-mcp?style=flat) - Archived; superseded by WordPress MCP Adapter.
- [Sanity MCP Server](https://github.com/sanity-io/sanity-mcp-server) ![GitHub stars](https://img.shields.io/github/stars/sanity-io/sanity-mcp-server?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/sanity-io/sanity-mcp-server?style=flat) - Archived; Sanity now offers a hosted remote MCP server instead.
- [Storyblok MCP Server](https://github.com/storyblok/mcp-server) ![GitHub stars](https://img.shields.io/github/stars/storyblok/mcp-server?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/storyblok/mcp-server?style=flat) - Archived innovation-phase Management MCP server.

---

## Related lists

- [postlight/awesome-cms](https://github.com/postlight/awesome-cms) ![GitHub stars](https://img.shields.io/github/stars/postlight/awesome-cms?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/postlight/awesome-cms?style=flat) - Open and closed source CMSs.
- [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) ![GitHub stars](https://img.shields.io/github/stars/punkpeye/awesome-mcp-servers?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/punkpeye/awesome-mcp-servers?style=flat) - MCP servers.
- [awesome-selfhosted/awesome-selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted) ![GitHub stars](https://img.shields.io/github/stars/awesome-selfhosted/awesome-selfhosted?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2023%2F08%2F22-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/awesome-selfhosted/awesome-selfhosted?style=flat) - Self-hosted software in general.
- [sindresorhus/awesome](https://github.com/sindresorhus/awesome) ![GitHub stars](https://img.shields.io/github/stars/sindresorhus/awesome?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/sindresorhus/awesome?style=flat) - The Awesome meta-list.

---

## Contributing

Contributions welcome — open a pull request to add a tool, fix a broken link, or suggest a category.

Prefer **durable official / project URLs**, short blurbs, and actively maintained projects. Add a ⭐ star badge for GitHub projects, and note commercial licenses and archived projects. Update both `README.md` and `README.ja.md` when you can.

---

## shvyac's awesome lists

All curated lists maintained by [shvyac](https://github.com/shvyac):

- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-AI-Powered-Executive-Dashboards?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-AI-Powered-Executive-Dashboards?style=flat&label=%F0%9F%8D%B4)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ai-tool-for-mechanical-engineering?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ai-tool-for-mechanical-engineering?style=flat&label=%F0%9F%8D%B4)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-audio-softwares?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-audio-softwares?style=flat&label=%F0%9F%8D%B4)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-azure-ai-dynamics365-security?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-azure-ai-dynamics365-security?style=flat&label=%F0%9F%8D%B4)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ballroom-dance?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ballroom-dance?style=flat&label=%F0%9F%8D%B4)
- [awesome-cad-cae](https://github.com/shvyac/awesome-cad-cae) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-cad-cae?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-cad-cae?style=flat&label=%F0%9F%8D%B4)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-cms-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-cms-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-dashboards-visualization?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-dashboards-visualization?style=flat&label=%F0%9F%8D%B4)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ghost-artists?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ghost-artists?style=flat&label=%F0%9F%8D%B4)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-hamradio?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-hamradio?style=flat&label=%F0%9F%8D%B4)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-hpc?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-hpc?style=flat&label=%F0%9F%8D%B4)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-iso27001-isms-tools?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-iso27001-isms-tools?style=flat&label=%F0%9F%8D%B4)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-local-llm?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-local-llm?style=flat&label=%F0%9F%8D%B4)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-m5stack-arduino?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-m5stack-arduino?style=flat&label=%F0%9F%8D%B4)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-map-gis?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-map-gis?style=flat&label=%F0%9F%8D%B4)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-mcp-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-mcp-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-meshless-cae?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-meshless-cae?style=flat&label=%F0%9F%8D%B4)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-online-services?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-online-services?style=flat&label=%F0%9F%8D%B4)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-open-source-solvers?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-open-source-solvers?style=flat&label=%F0%9F%8D%B4)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-osint-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-osint-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-physical-ai-kaizen?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-physical-ai-kaizen?style=flat&label=%F0%9F%8D%B4)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-quantum?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-quantum?style=flat&label=%F0%9F%8D%B4)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-redmine-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-redmine-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-requirements-system-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-requirements-system-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-trading-stock?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-trading-stock?style=flat&label=%F0%9F%8D%B4)
