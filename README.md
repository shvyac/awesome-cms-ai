# Awesome CMS & AI

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[日本語版はこちら / Japanese](README.ja.md)

A curated list of open-source **content management systems (CMS)** and the tools to drive them from **AI and MCP** — headless CMS, website CMS, Git-based / flat-file CMS, plus official and community MCP servers and MCP building blocks.

**Discovery list only** — not a ranking. Check each project's license (open source / open core / commercial). Badges show GitHub stats — ⭐ stars, latest release date (YYYY/MM/DD) and last commit — refreshed daily by [shvyac/b](https://github.com/shvyac/b).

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

- [Strapi](https://strapi.io/) ![](https://shvyac.github.io/b/strapi/strapi.svg) - The leading open-source headless CMS (MIT), 100% JavaScript / TypeScript; official Strapi MCP server is now GA. ([GitHub](https://github.com/strapi/strapi))
- [Payload](https://payloadcms.com/) ![](https://shvyac.github.io/b/payloadcms/payload.svg) - Open-source, fullstack Next.js framework: TypeScript backend and admin panel, usable as a headless CMS. ([GitHub](https://github.com/payloadcms/payload))
- [Directus](https://directus.com/) ![](https://shvyac.github.io/b/directus/directus.svg) - Turns any SQL database into a headless CMS with instant REST / GraphQL APIs and an admin app. ([GitHub](https://github.com/directus/directus))
- [Keystone](https://keystonejs.com/) ![](https://shvyac.github.io/b/keystonejs/keystone.svg) - Headless CMS for Node.js built with GraphQL and React (by Thinkmill). ([GitHub](https://github.com/keystonejs/keystone))
- [Builder.io](https://www.builder.io/) ![](https://shvyac.github.io/b/BuilderIO/builder.svg) - Visual, drag-and-drop headless CMS and page builder for React, Vue, Svelte, Qwik, and more; now positioned around AI agents. ([GitHub](https://github.com/BuilderIO/builder))
- [Webiny](https://www.webiny.com/) ![](https://shvyac.github.io/b/webiny/webiny-js.svg) - Self-hosted serverless CMS on AWS (Lambda, DynamoDB, S3) with multi-tenancy and a built-in MCP server ("AI-programmable CMS"). ([GitHub](https://github.com/webiny/webiny-js))
- [Sanity Studio](https://www.sanity.io/) ![](https://shvyac.github.io/b/sanity-io/sanity.svg) - Open-source, React-based editing studio for the hosted Sanity Content Lake ("Content Operating System"). ([GitHub](https://github.com/sanity-io/sanity))
- [Squidex](https://squidex.io/) ![](https://shvyac.github.io/b/Squidex/squidex.svg) - Open-source (MIT) .NET headless CMS and content hub; supports MongoDB, PostgreSQL, MySQL, and SQL Server. ([GitHub](https://github.com/Squidex/squidex))
- [CrafterCMS](https://craftercms.com/) ![](https://shvyac.github.io/b/craftersoftware/craftercms.svg) - Git-based, headless-first enterprise CMS (Java); CrafterCMS AI adds agentic authoring and an MCP plugin. ([GitHub](https://github.com/craftersoftware/craftercms))
- [Hatamoto](https://hatamoto.dev/) ![](https://shvyac.github.io/b/Zen-Labs-Corp/hatamoto.svg) - Self-hosted Go CMS with signed WebAssembly plugins, auto-updates, MCP support and built-in AI analytics (positioned as a WordPress alternative). ([GitHub](https://github.com/Zen-Labs-Corp/hatamoto))
- [microfeed](https://github.com/microfeed/microfeed) ![](https://shvyac.github.io/b/microfeed/microfeed.svg) - Agentic CMS self-hosted on Cloudflare (podcasts, blogs, photos, videos, links); v1.1 adds an MCP server and public tags.
- [Andesine](https://github.com/vriteio/andesine) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/vriteio/andesine.svg) - Open-source (AGPL-3.0) content workspace from Vrite: headless CMS, knowledge base and docs platform in one, with real-time Markdown editing, two-way GitHub sync, an API / SDK and a built-in MCP server.

---

## Website & publishing CMS

Traditional CMSs that manage and render the site.

- [WordPress](https://wordpress.org/) ![](https://shvyac.github.io/b/WordPress/WordPress.svg) - The world's most-used CMS (GitHub repo is a read-only SVN mirror; contribute via wordpress-develop). ([GitHub](https://github.com/WordPress/WordPress))
- [Ghost](https://ghost.org/) ![](https://shvyac.github.io/b/TryGhost/Ghost.svg) - Open-source publishing platform for blogs, memberships, subscriptions, and newsletters (Ghost 6). ([GitHub](https://github.com/TryGhost/Ghost))
- [EmDash](https://emdashcms.com/) ![](https://shvyac.github.io/b/emdash-cms/emdash.svg) - Full-stack TypeScript CMS built on Astro, pitched as the "spiritual successor to WordPress"; started at Cloudflare, MIT-licensed, 1.0 released Sep 2026. ([GitHub](https://github.com/emdash-cms/emdash))
- [Wagtail](https://wagtail.org/) ![](https://shvyac.github.io/b/wagtail/wagtail.svg) - Django CMS focused on flexibility and editor experience (by Torchbox). ([GitHub](https://github.com/wagtail/wagtail))
- [Halo](https://www.halo.run/) ![](https://shvyac.github.io/b/halo-dev/halo.svg) - Java-based site builder for blogs, knowledge bases, company sites, and shops (popular in China). ([GitHub](https://github.com/halo-dev/halo))
- [django CMS](https://www.django-cms.org/) ![](https://shvyac.github.io/b/django-cms/django-cms.svg) - Enterprise-friendly, BSD-licensed CMS for Django. ([GitHub](https://github.com/django-cms/django-cms))
- [Drupal](https://new.drupal.org/) ![](https://shvyac.github.io/b/drupal/drupal.svg) - Enterprise / public-sector CMS; now ships Drupal CMS and Drupal AI (GitHub repo is a mirror). ([GitHub](https://github.com/drupal/drupal))
- [Joomla](https://www.joomla.org/) ![](https://shvyac.github.io/b/joomla/joomla-cms.svg) - Long-standing PHP CMS with built-in multilingual support (Joomla 6). ([GitHub](https://github.com/joomla/joomla-cms))
- [Orchard Core](https://orchardcore.net/) ![](https://shvyac.github.io/b/OrchardCMS/OrchardCore.svg) - Modular, multi-tenant CMS and application framework on ASP.NET Core (.NET Foundation). ([GitHub](https://github.com/OrchardCMS/OrchardCore))
- [Umbraco](https://umbraco.com/) ![](https://shvyac.github.io/b/umbraco/Umbraco-CMS.svg) - Open-source ASP.NET Core CMS, now pitched as "agent-ready". ([GitHub](https://github.com/umbraco/Umbraco-CMS))
- [October CMS](https://octobercms.com/) ![](https://shvyac.github.io/b/octobercms/october.svg) - Laravel-based CMS (commercial license since v3). ([GitHub](https://github.com/octobercms/october))
- [Statamic](https://statamic.com/) ![](https://shvyac.github.io/b/statamic/cms.svg) - Laravel CMS with flat-file or database storage; free Core, paid Pro. ([GitHub](https://github.com/statamic/cms))
- [ApostropheCMS](https://apostrophecms.com/) ![](https://shvyac.github.io/b/apostrophecms/apostrophe.svg) - Node.js CMS with in-context editing plus headless APIs (MIT core). ([GitHub](https://github.com/apostrophecms/apostrophe))
- [Craft CMS](https://craftcms.com/) ![](https://shvyac.github.io/b/craftcms/cms.svg) - Flexible content-modeling PHP CMS (commercial license; by Pixel & Tonic). ([GitHub](https://github.com/craftcms/cms))
- [Pimcore](https://pimcore.com/) ![](https://shvyac.github.io/b/pimcore/pimcore.svg) - Open-core data & experience platform (PIM, MDM, DAM, CMS, commerce). ([GitHub](https://github.com/pimcore/pimcore))
- [Typecho](https://typecho.org/) ![](https://shvyac.github.io/b/typecho/typecho.svg) - Lightweight PHP blogging platform. ([GitHub](https://github.com/typecho/typecho))
- [Kaleta](https://github.com/phprs-cms/kaletacms) ![](https://shvyac.github.io/b/phprs-cms/kaletacms.svg) - Open-source PHP CMS for business websites with a visual page builder and a token design system; Claude can operate it over MCP.

---

## Git-based & flat-file CMS

No database: content lives in Markdown / YAML files or your Git repo.

- [Decap CMS](https://decapcms.org/) ![](https://shvyac.github.io/b/decaporg/decap-cms.svg) - Git-based CMS for static site generators (formerly Netlify CMS); MIT, independent and EU-maintained. ([GitHub](https://github.com/decaporg/decap-cms))
- [Sveltia CMS](https://sveltiacms.app/) ![](https://shvyac.github.io/b/sveltia/sveltia-cms.svg) - Modern successor to Netlify / Decap CMS with better UX, i18n, and mobile support. ([GitHub](https://github.com/sveltia/sveltia-cms))
- [TinaCMS](https://tina.io/) ![](https://shvyac.github.io/b/tinacms/tinacms.svg) - Markdown-based headless CMS with visual editing; content stays in your GitHub repo. ([GitHub](https://github.com/tinacms/tinacms))
- [Grav](https://getgrav.org/) ![](https://shvyac.github.io/b/getgrav/grav.svg) - Fast flat-file CMS (PHP, Markdown, Twig); recent versions add a first-party REST API and MCP server. ([GitHub](https://github.com/getgrav/grav))
- [Kirby](https://getkirby.com/) ![](https://shvyac.github.io/b/getkirby/kirby.svg) - File-based PHP CMS with a polished panel (commercial license). ([GitHub](https://github.com/getkirby/kirby))
- [Bludit](https://www.bludit.com/) ![](https://shvyac.github.io/b/bludit/bludit.svg) - Simple, fast flat-file CMS using JSON storage. ([GitHub](https://github.com/bludit/bludit))

---

## AI & MCP: official CMS integrations

Official Model Context Protocol (MCP) servers and AI plugins from CMS vendors — let Claude and other agents read and edit content.

- [WordPress MCP Adapter](https://github.com/WordPress/mcp-adapter) ![](https://shvyac.github.io/b/WordPress/mcp-adapter.svg) - Official adapter exposing WordPress core, plugin, and theme abilities (Abilities API) to MCP clients.
- [WordPress AI](https://github.com/WordPress/ai) ![](https://shvyac.github.io/b/WordPress/ai.svg) - Official AI features and experiments plugin for WordPress.
- [Directus MCP](https://github.com/directus/mcp) ![](https://shvyac.github.io/b/directus/mcp.svg) - Official Directus content MCP server for working with your data in LLMs.
- [Contentful MCP Server](https://github.com/contentful/contentful-mcp-server) ![](https://shvyac.github.io/b/contentful/contentful-mcp-server.svg) - Official MCP server for the Contentful Management API.
- [Umbraco CMS MCP (Dev)](https://github.com/umbraco/Umbraco-CMS-MCP-Dev) ![](https://shvyac.github.io/b/umbraco/Umbraco-CMS-MCP-Dev.svg) - Official Umbraco MCP server for developers working with the back office.
- [Wix MCP](https://github.com/wix/wix-mcp) ![](https://shvyac.github.io/b/wix/wix-mcp.svg) - Official Wix MCP server.
- [MainWP MCP](https://github.com/mainwp/mainwp-mcp) ![](https://shvyac.github.io/b/mainwp/mainwp-mcp.svg) - Official MainWP MCP server for managing many WordPress sites from AI clients, with previews and approval before destructive changes.

---

## AI & MCP: community MCP servers for CMS

Third-party MCP servers — review code and permissions before connecting them to production content.

- [Ghost MCP](https://github.com/MFYDev/ghost-mcp) ![](https://shvyac.github.io/b/MFYDev/ghost-mcp.svg) - Manage a Ghost blog (posts, members, newsletters) from Claude and other LLM clients.
- [Payload CMS MCP](https://github.com/disruption-hub/payloadcmsmcp) ![](https://shvyac.github.io/b/disruption-hub/payloadcmsmcp.svg) - MCP server for Payload CMS development and content.
- [MCP WordPress](https://github.com/docdyhr/mcp-wordpress) ![](https://shvyac.github.io/b/docdyhr/mcp-wordpress.svg) - MCP server for managing WordPress sites via the REST API.
- [Strapi MCP Server](https://github.com/misterboe/strapi-mcp-server) ![](https://shvyac.github.io/b/misterboe/strapi-mcp-server.svg) - Community MCP server for Strapi content.
- [Kirby MCP](https://github.com/bnomei/kirby-mcp) ![](https://shvyac.github.io/b/bnomei/kirby-mcp.svg) - CLI-first MCP server for Kirby CMS projects (blueprints, templates, runtime, knowledge base).
- [Elementor MCP](https://github.com/msrbuilds/elementor-mcp) ![](https://shvyac.github.io/b/msrbuilds/elementor-mcp.svg) - WordPress plugin that exposes Elementor page building and site content to MCP clients (200+ free tools; Pro adds more).

---

## AI & MCP: building blocks

Specs, SDKs, registries, and directories for building or finding MCP servers.

- [Model Context Protocol](https://modelcontextprotocol.io/) ![](https://shvyac.github.io/b/modelcontextprotocol/servers.svg) - Official spec and docs; the linked repo holds the reference server implementations. ([GitHub](https://github.com/modelcontextprotocol/servers))
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) ![](https://shvyac.github.io/b/modelcontextprotocol/python-sdk.svg) - Official Python SDK for MCP servers and clients.
- [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk) ![](https://shvyac.github.io/b/modelcontextprotocol/typescript-sdk.svg) - Official TypeScript SDK for MCP servers and clients.
- [MCP Inspector](https://github.com/modelcontextprotocol/inspector) ![](https://shvyac.github.io/b/modelcontextprotocol/inspector.svg) - Visual testing and debugging tool for MCP servers.
- [MCP Registry](https://github.com/modelcontextprotocol/registry) ![](https://shvyac.github.io/b/modelcontextprotocol/registry.svg) - Community-driven registry service for MCP servers.
- [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) ![](https://shvyac.github.io/b/punkpeye/awesome-mcp-servers.svg) - The largest curated list of MCP servers.

---

## Archived / deprecated

Kept for reference; no longer maintained or superseded.

- [WordPress MCP (Automattic)](https://github.com/Automattic/wordpress-mcp) ![](https://shvyac.github.io/b/Automattic/wordpress-mcp.svg) - Archived; superseded by WordPress MCP Adapter.
- [Sanity MCP Server](https://github.com/sanity-io/sanity-mcp-server) ![](https://shvyac.github.io/b/sanity-io/sanity-mcp-server.svg) - Archived; Sanity now offers a hosted remote MCP server instead.
- [Storyblok MCP Server](https://github.com/storyblok/mcp-server) ![](https://shvyac.github.io/b/storyblok/mcp-server.svg) - Archived innovation-phase Management MCP server.
- [Webflow MCP Server](https://github.com/webflow/mcp-server) ![](https://shvyac.github.io/b/webflow/mcp-server.svg) - Archived; official MCP server for the Webflow Data API.

---

## Related lists

- [postlight/awesome-cms](https://github.com/postlight/awesome-cms) ![](https://shvyac.github.io/b/postlight/awesome-cms.svg) - Open and closed source CMSs.
- [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) ![](https://shvyac.github.io/b/punkpeye/awesome-mcp-servers.svg) - MCP servers.
- [awesome-selfhosted/awesome-selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted) ![](https://shvyac.github.io/b/awesome-selfhosted/awesome-selfhosted.svg) - Self-hosted software in general.
- [sindresorhus/awesome](https://github.com/sindresorhus/awesome) ![](https://shvyac.github.io/b/sindresorhus/awesome.svg) - The Awesome meta-list.

---

## Contributing

Contributions welcome — open a pull request to add a tool, fix a broken link, or suggest a category.

Prefer **durable official / project URLs**, short blurbs, and actively maintained projects. Add a ⭐ star badge for GitHub projects, and note commercial licenses and archived projects. Update both `README.md` and `README.ja.md` when you can.

---

## shvyac's awesome lists

All curated lists maintained by [shvyac](https://github.com/shvyac):

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![](https://shvyac.github.io/b/_/awesome-ai-dev-tools.svg)
- [awesome-ai-image-video-music](https://github.com/shvyac/awesome-ai-image-video-music) ![](https://shvyac.github.io/b/_/awesome-ai-image-video-music.svg)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![](https://shvyac.github.io/b/_/awesome-AI-Powered-Executive-Dashboards.svg)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![](https://shvyac.github.io/b/_/awesome-ai-tool-for-mechanical-engineering.svg)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![](https://shvyac.github.io/b/_/awesome-audio-softwares.svg)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![](https://shvyac.github.io/b/_/awesome-automotive-cae.svg)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![](https://shvyac.github.io/b/_/awesome-automotive-todo-mcp.svg)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![](https://shvyac.github.io/b/_/awesome-azure-ai-dynamics365-security.svg)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![](https://shvyac.github.io/b/_/awesome-ballroom-dance.svg)
- [awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/_/awesome-cad-cam-cae.svg)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![](https://shvyac.github.io/b/_/awesome-cms-ai.svg)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![](https://shvyac.github.io/b/_/awesome-compute-cluster-ai.svg)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![](https://shvyac.github.io/b/_/awesome-dashboards-visualization.svg)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![](https://shvyac.github.io/b/_/awesome-ghost-artists.svg)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![](https://shvyac.github.io/b/_/awesome-hamradio.svg)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![](https://shvyac.github.io/b/_/awesome-hpc.svg)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![](https://shvyac.github.io/b/_/awesome-iso27001-isms-tools.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![](https://shvyac.github.io/b/_/awesome-m5stack-arduino.svg)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![](https://shvyac.github.io/b/_/awesome-map-gis.svg)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![](https://shvyac.github.io/b/_/awesome-meshless-cae.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/_/awesome-open-source-solvers.svg)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![](https://shvyac.github.io/b/_/awesome-osint-ai.svg)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![](https://shvyac.github.io/b/_/awesome-physical-ai-kaizen.svg)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![](https://shvyac.github.io/b/_/awesome-quantum.svg)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![](https://shvyac.github.io/b/_/awesome-redmine-ai.svg)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/_/awesome-requirements-system-ai.svg)
- [awesome-reverse-engineering-ai](https://github.com/shvyac/awesome-reverse-engineering-ai) ![](https://shvyac.github.io/b/_/awesome-reverse-engineering-ai.svg)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![](https://shvyac.github.io/b/_/awesome-trading-stock.svg)
- [awesome-vpn-router-security](https://github.com/shvyac/awesome-vpn-router-security) ![](https://shvyac.github.io/b/_/awesome-vpn-router-security.svg)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![](https://shvyac.github.io/b/_/awesome-web-app-design.svg)
