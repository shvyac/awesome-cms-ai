# Awesome CMS & AI（日本語）

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[English README](README.md)

オープンソースの **CMS（コンテンツ管理システム）** と、それを **AI・MCP** から操作するためのツールを集めたキュレーションリスト。ヘッドレス CMS、Web サイト向け CMS、Git ベース／フラットファイル CMS、そして CMS 公式・コミュニティ製の MCP サーバーと MCP 基盤ツールを紹介します。

**発見用のリストです**（ランキングではありません）。ライセンス（オープンソース／オープンコア／商用）は各プロジェクトで確認してください。バッジは GitHub の統計(⭐ スター数・最新リリース日 YYYY/MM/DD・最終コミット)を示し、[shvyac/b](https://github.com/shvyac/b) が毎日更新します。

## 目次

- [ヘッドレス CMS](#ヘッドレス-cms)
- [Web サイト・パブリッシング向け CMS](#web-サイトパブリッシング向け-cms)
- [Git ベース・フラットファイル CMS](#git-ベースフラットファイル-cms)
- [AI・MCP：CMS 公式の連携](#aimcpcms-公式の連携)
- [AI・MCP：コミュニティ製の CMS 用 MCP サーバー](#aimcpコミュニティ製の-cms-用-mcp-サーバー)
- [AI・MCP：基盤ツール](#aimcp基盤ツール)
- [アーカイブ・非推奨](#アーカイブ非推奨)
- [関連リスト](#関連リスト)
- [コントリビュート](#コントリビュート)
- [shvyac の awesome リスト](#shvyac-の-awesome-リスト)

---

## ヘッドレス CMS

REST／GraphQL API でコンテンツを配信し、フロントエンドは自由に選べる CMS。

- [Strapi](https://strapi.io/) ![](https://shvyac.github.io/b/strapi/strapi.svg) - 代表的なオープンソースのヘッドレス CMS（MIT）。JavaScript／TypeScript 製。公式の Strapi MCP サーバーが正式リリース（GA）済み。 ([GitHub](https://github.com/strapi/strapi))
- [Payload](https://payloadcms.com/) ![](https://shvyac.github.io/b/payloadcms/payload.svg) - オープンソースのフルスタック Next.js フレームワーク。TypeScript のバックエンドと管理画面を備え、ヘッドレス CMS として使える。 ([GitHub](https://github.com/payloadcms/payload))
- [Directus](https://directus.com/) ![](https://shvyac.github.io/b/directus/directus.svg) - 既存の SQL データベースをそのままヘッドレス CMS にし、REST／GraphQL API と管理画面を提供。 ([GitHub](https://github.com/directus/directus))
- [Keystone](https://keystonejs.com/) ![](https://shvyac.github.io/b/keystonejs/keystone.svg) - GraphQL と React で作られた Node.js 向けヘッドレス CMS（Thinkmill 製）。 ([GitHub](https://github.com/keystonejs/keystone))
- [Builder.io](https://www.builder.io/) ![](https://shvyac.github.io/b/BuilderIO/builder.svg) - React、Vue、Svelte、Qwik などに対応した、ドラッグ＆ドロップのビジュアル型ヘッドレス CMS・ページビルダー。現在は AI エージェントを前面に打ち出している。 ([GitHub](https://github.com/BuilderIO/builder))
- [Webiny](https://www.webiny.com/) ![](https://shvyac.github.io/b/webiny/webiny-js.svg) - AWS 上で動くセルフホスト型サーバーレス CMS（Lambda、DynamoDB、S3）。マルチテナント対応で MCP サーバーを内蔵（「AI でプログラムできる CMS」）。 ([GitHub](https://github.com/webiny/webiny-js))
- [Sanity Studio](https://www.sanity.io/) ![](https://shvyac.github.io/b/sanity-io/sanity.svg) - クラウド型の Sanity Content Lake 向けの、React ベースでオープンソースの編集画面（Sanity は「Content Operating System」を標榜）。 ([GitHub](https://github.com/sanity-io/sanity))
- [Squidex](https://squidex.io/) ![](https://shvyac.github.io/b/Squidex/squidex.svg) - オープンソース（MIT）の .NET 製ヘッドレス CMS・コンテンツハブ。MongoDB、PostgreSQL、MySQL、SQL Server に対応。 ([GitHub](https://github.com/Squidex/squidex))
- [CrafterCMS](https://craftercms.com/) ![](https://shvyac.github.io/b/craftersoftware/craftercms.svg) - Git ベースでヘッドレス志向のエンタープライズ CMS（Java 製）。CrafterCMS AI でエージェント型のコンテンツ作成と MCP プラグインを追加。 ([GitHub](https://github.com/craftersoftware/craftercms))
- [Hatamoto](https://hatamoto.dev/) ![](https://shvyac.github.io/b/Zen-Labs-Corp/hatamoto.svg) - Go 製のセルフホスト型 CMS。署名付き WebAssembly プラグイン、自動アップデート、MCP 対応、AI 分析を内蔵（WordPress 代替を志向）。 ([GitHub](https://github.com/Zen-Labs-Corp/hatamoto))
- [microfeed](https://github.com/microfeed/microfeed) ![](https://shvyac.github.io/b/microfeed/microfeed.svg) - Cloudflare 上でセルフホストするエージェント型 CMS（ポッドキャスト、ブログ、写真、動画など）。v1.1 で MCP サーバーと公開タグを追加。
- [Andesine](https://github.com/vriteio/andesine) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/vriteio/andesine.svg) - Vrite 製のオープンソース（AGPL-3.0）コンテンツワークスペース。ヘッドレス CMS・ナレッジベース・ドキュメント基盤を一体化し、リアルタイム Markdown 編集、GitHub との双方向同期、API／SDK、MCP サーバーを内蔵。

---

## Web サイト・パブリッシング向け CMS

サイトの管理と表示を一体で行う従来型の CMS。

- [WordPress](https://wordpress.org/) ![](https://shvyac.github.io/b/WordPress/WordPress.svg) - 世界で最も使われている CMS（GitHub のリポジトリは SVN の読み取り専用ミラー。開発参加は wordpress-develop から）。 ([GitHub](https://github.com/WordPress/WordPress))
- [Ghost](https://ghost.org/) ![](https://shvyac.github.io/b/TryGhost/Ghost.svg) - ブログ、会員制、サブスクリプション、ニュースレター向けのオープンソース出版プラットフォーム（Ghost 6）。 ([GitHub](https://github.com/TryGhost/Ghost))
- [EmDash](https://emdashcms.com/) ![](https://shvyac.github.io/b/emdash-cms/emdash.svg) - Astro ベースのフルスタック TypeScript CMS。「WordPress の精神的後継」を掲げる。Cloudflare 発、MIT ライセンス。2026 年 9 月に 1.0 をリリース。 ([GitHub](https://github.com/emdash-cms/emdash))
- [Wagtail](https://wagtail.org/) ![](https://shvyac.github.io/b/wagtail/wagtail.svg) - 柔軟性と編集体験を重視した Django ベースの CMS（Torchbox 製）。 ([GitHub](https://github.com/wagtail/wagtail))
- [Halo](https://www.halo.run/) ![](https://shvyac.github.io/b/halo-dev/halo.svg) - ブログ、ナレッジベース、企業サイト、EC サイトまで作れる Java 製のサイト構築ツール（中国で人気）。 ([GitHub](https://github.com/halo-dev/halo))
- [django CMS](https://www.django-cms.org/) ![](https://shvyac.github.io/b/django-cms/django-cms.svg) - エンタープライズでも使いやすい、BSD ライセンスの Django 用 CMS。 ([GitHub](https://github.com/django-cms/django-cms))
- [Drupal](https://new.drupal.org/) ![](https://shvyac.github.io/b/drupal/drupal.svg) - 大規模サイトや公共機関向けの CMS。現在は Drupal CMS と Drupal AI を提供（GitHub のリポジトリはミラー）。 ([GitHub](https://github.com/drupal/drupal))
- [Joomla](https://www.joomla.org/) ![](https://shvyac.github.io/b/joomla/joomla-cms.svg) - 多言語対応を標準で備えた老舗の PHP 製 CMS（Joomla 6）。 ([GitHub](https://github.com/joomla/joomla-cms))
- [Orchard Core](https://orchardcore.net/) ![](https://shvyac.github.io/b/OrchardCMS/OrchardCore.svg) - ASP.NET Core 上のモジュール式・マルチテナント対応 CMS 兼アプリケーションフレームワーク（.NET Foundation）。 ([GitHub](https://github.com/OrchardCMS/OrchardCore))
- [Umbraco](https://umbraco.com/) ![](https://shvyac.github.io/b/umbraco/Umbraco-CMS.svg) - ASP.NET Core 製のオープンソース CMS。現在は「AI エージェント対応」を打ち出している。 ([GitHub](https://github.com/umbraco/Umbraco-CMS))
- [October CMS](https://octobercms.com/) ![](https://shvyac.github.io/b/octobercms/october.svg) - Laravel ベースの CMS（v3 から商用ライセンス）。 ([GitHub](https://github.com/octobercms/october))
- [Statamic](https://statamic.com/) ![](https://shvyac.github.io/b/statamic/cms.svg) - フラットファイルとデータベースのどちらでも保存できる Laravel 製 CMS。Core は無料、Pro は有料。 ([GitHub](https://github.com/statamic/cms))
- [ApostropheCMS](https://apostrophecms.com/) ![](https://shvyac.github.io/b/apostrophecms/apostrophe.svg) - ページ上で直接編集でき、ヘッドレス API も備えた Node.js 製 CMS（コア部分は MIT）。 ([GitHub](https://github.com/apostrophecms/apostrophe))
- [Craft CMS](https://craftcms.com/) ![](https://shvyac.github.io/b/craftcms/cms.svg) - コンテンツ構造を柔軟に設計できる PHP 製 CMS（商用ライセンス、Pixel & Tonic 製）。 ([GitHub](https://github.com/craftcms/cms))
- [Pimcore](https://pimcore.com/) ![](https://shvyac.github.io/b/pimcore/pimcore.svg) - オープンコアのデータ・体験管理基盤（PIM、MDM、DAM、CMS、EC）。 ([GitHub](https://github.com/pimcore/pimcore))
- [Typecho](https://typecho.org/) ![](https://shvyac.github.io/b/typecho/typecho.svg) - 軽量な PHP 製ブログ。 ([GitHub](https://github.com/typecho/typecho))
- [Kaleta](https://github.com/phprs-cms/kaletacms) ![](https://shvyac.github.io/b/phprs-cms/kaletacms.svg) - ビジュアルページビルダーとトークン式デザインシステムを備えた PHP 製のビジネスサイト向けオープンソース CMS。MCP 経由で Claude から操作可能。

---

## Git ベース・フラットファイル CMS

データベース不要。コンテンツは Markdown／YAML ファイルや Git リポジトリに保存。

- [Decap CMS](https://decapcms.org/) ![](https://shvyac.github.io/b/decaporg/decap-cms.svg) - 静的サイトジェネレーター向けの Git ベース CMS（旧 Netlify CMS）。MIT ライセンスで、独立した EU のチームが保守。 ([GitHub](https://github.com/decaporg/decap-cms))
- [Sveltia CMS](https://sveltiacms.app/) ![](https://shvyac.github.io/b/sveltia/sveltia-cms.svg) - Netlify／Decap CMS のモダンな後継。UX、多言語対応、モバイル対応を改善。 ([GitHub](https://github.com/sveltia/sveltia-cms))
- [TinaCMS](https://tina.io/) ![](https://shvyac.github.io/b/tinacms/tinacms.svg) - ビジュアル編集ができる Markdown ベースのヘッドレス CMS。コンテンツは自分の GitHub リポジトリに保存される。 ([GitHub](https://github.com/tinacms/tinacms))
- [Grav](https://getgrav.org/) ![](https://shvyac.github.io/b/getgrav/grav.svg) - 高速なフラットファイル CMS（PHP、Markdown、Twig）。最近のバージョンで公式の REST API と MCP サーバーを追加。 ([GitHub](https://github.com/getgrav/grav))
- [Kirby](https://getkirby.com/) ![](https://shvyac.github.io/b/getkirby/kirby.svg) - 洗練された管理画面を持つファイルベースの PHP 製 CMS（商用ライセンス）。 ([GitHub](https://github.com/getkirby/kirby))
- [Bludit](https://www.bludit.com/) ![](https://shvyac.github.io/b/bludit/bludit.svg) - JSON で保存する、シンプルで高速なフラットファイル CMS。 ([GitHub](https://github.com/bludit/bludit))

---

## AI・MCP：CMS 公式の連携

CMS ベンダー公式の MCP（Model Context Protocol）サーバーと AI プラグイン。Claude などのエージェントからコンテンツを読み書きできる。

- [WordPress MCP Adapter](https://github.com/WordPress/mcp-adapter) ![](https://shvyac.github.io/b/WordPress/mcp-adapter.svg) - WordPress 公式。コア・プラグイン・テーマの機能（Abilities API）を MCP クライアントから呼び出せるようにするアダプター。
- [WordPress AI](https://github.com/WordPress/ai) ![](https://shvyac.github.io/b/WordPress/ai.svg) - WordPress 公式の AI 機能・実験用プラグイン。
- [Directus MCP](https://github.com/directus/mcp) ![](https://shvyac.github.io/b/directus/mcp.svg) - Directus 公式のコンテンツ MCP サーバー。LLM からデータを扱える。
- [Contentful MCP Server](https://github.com/contentful/contentful-mcp-server) ![](https://shvyac.github.io/b/contentful/contentful-mcp-server.svg) - Contentful 公式。Management API 用の MCP サーバー。
- [Umbraco CMS MCP (Dev)](https://github.com/umbraco/Umbraco-CMS-MCP-Dev) ![](https://shvyac.github.io/b/umbraco/Umbraco-CMS-MCP-Dev.svg) - Umbraco 公式の開発者向け MCP サーバー（バックオフィス操作用）。
- [Wix MCP](https://github.com/wix/wix-mcp) ![](https://shvyac.github.io/b/wix/wix-mcp.svg) - Wix 公式の MCP サーバー。
- [MainWP MCP](https://github.com/mainwp/mainwp-mcp) ![](https://shvyac.github.io/b/mainwp/mainwp-mcp.svg) - MainWP 公式の MCP サーバー。複数の WordPress サイトを AI クライアントから管理でき、破壊的な変更の前にプレビューと承認を挟む。

---

## AI・MCP：コミュニティ製の CMS 用 MCP サーバー

サードパーティ製の MCP サーバー。本番コンテンツに接続する前にコードと権限を確認すること。

- [Ghost MCP](https://github.com/MFYDev/ghost-mcp) ![](https://shvyac.github.io/b/MFYDev/ghost-mcp.svg) - Claude などの LLM クライアントから Ghost ブログ（記事、会員、ニュースレター）を管理。
- [Payload CMS MCP](https://github.com/disruption-hub/payloadcmsmcp) ![](https://shvyac.github.io/b/disruption-hub/payloadcmsmcp.svg) - Payload CMS の開発とコンテンツ操作用の MCP サーバー。
- [MCP WordPress](https://github.com/docdyhr/mcp-wordpress) ![](https://shvyac.github.io/b/docdyhr/mcp-wordpress.svg) - REST API 経由で WordPress サイトを管理する MCP サーバー。
- [Strapi MCP Server](https://github.com/misterboe/strapi-mcp-server) ![](https://shvyac.github.io/b/misterboe/strapi-mcp-server.svg) - Strapi のコンテンツを扱うコミュニティ製 MCP サーバー。
- [Kirby MCP](https://github.com/bnomei/kirby-mcp) ![](https://shvyac.github.io/b/bnomei/kirby-mcp.svg) - Kirby CMS プロジェクト向けの CLI 中心の MCP サーバー（ブループリント、テンプレート、実行環境、ナレッジベース）。
- [Elementor MCP](https://github.com/msrbuilds/elementor-mcp) ![](https://shvyac.github.io/b/msrbuilds/elementor-mcp.svg) - Elementor のページ作成とサイトのコンテンツを MCP クライアントから操作できる WordPress プラグイン（無料で 200 以上のツール、Pro で追加）。

---

## AI・MCP：基盤ツール

MCP サーバーを作ったり探したりするための仕様、SDK、レジストリ、一覧。

- [Model Context Protocol](https://modelcontextprotocol.io/) ![](https://shvyac.github.io/b/modelcontextprotocol/servers.svg) - 公式の仕様とドキュメント。リンク先のリポジトリにはリファレンス実装のサーバー群がある。 ([GitHub](https://github.com/modelcontextprotocol/servers))
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) ![](https://shvyac.github.io/b/modelcontextprotocol/python-sdk.svg) - MCP サーバー・クライアント用の公式 Python SDK。
- [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk) ![](https://shvyac.github.io/b/modelcontextprotocol/typescript-sdk.svg) - MCP サーバー・クライアント用の公式 TypeScript SDK。
- [MCP Inspector](https://github.com/modelcontextprotocol/inspector) ![](https://shvyac.github.io/b/modelcontextprotocol/inspector.svg) - MCP サーバーの動作確認・デバッグ用ツール。
- [MCP Registry](https://github.com/modelcontextprotocol/registry) ![](https://shvyac.github.io/b/modelcontextprotocol/registry.svg) - コミュニティ主導の MCP サーバーレジストリ。
- [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) ![](https://shvyac.github.io/b/punkpeye/awesome-mcp-servers.svg) - 最大級の MCP サーバー一覧。

---

## アーカイブ・非推奨

参考として残しているが、メンテナンスは終了または後継に移行。

- [WordPress MCP (Automattic)](https://github.com/Automattic/wordpress-mcp) ![](https://shvyac.github.io/b/Automattic/wordpress-mcp.svg) - アーカイブ済み。WordPress MCP Adapter に置き換え。
- [Sanity MCP Server](https://github.com/sanity-io/sanity-mcp-server) ![](https://shvyac.github.io/b/sanity-io/sanity-mcp-server.svg) - アーカイブ済み。現在はクラウドのリモート MCP サーバーが提供されている。
- [Storyblok MCP Server](https://github.com/storyblok/mcp-server) ![](https://shvyac.github.io/b/storyblok/mcp-server.svg) - アーカイブ済み（試験段階だった Management 用 MCP サーバー）。
- [Webflow MCP Server](https://github.com/webflow/mcp-server) ![](https://shvyac.github.io/b/webflow/mcp-server.svg) - アーカイブ済み。Webflow 公式の Data API 用 MCP サーバー。

---

## 関連リスト

- [postlight/awesome-cms](https://github.com/postlight/awesome-cms) ![](https://shvyac.github.io/b/postlight/awesome-cms.svg) - オープンソースと商用の CMS 一覧。
- [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) ![](https://shvyac.github.io/b/punkpeye/awesome-mcp-servers.svg) - MCP サーバー。
- [awesome-selfhosted/awesome-selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted) ![](https://shvyac.github.io/b/awesome-selfhosted/awesome-selfhosted.svg) - セルフホスト可能なソフトウェア全般。
- [sindresorhus/awesome](https://github.com/sindresorhus/awesome) ![](https://shvyac.github.io/b/sindresorhus/awesome.svg) - Awesome リストのメタリスト。

---

## コントリビュート

追加・リンク切れ修正・カテゴリ提案などのプルリクエストを歓迎します。

**公式／プロジェクトの恒久的な URL**、短い説明、活発にメンテナンスされているプロジェクトを優先してください。GitHub プロジェクトには ⭐ バッジを付け、商用ライセンスやアーカイブ済みのものは注記してください。可能なら `README.md` と `README.ja.md` の両方を更新してください。

---

## shvyac の awesome リスト

[shvyac](https://github.com/shvyac) が管理しているキュレーションリストの一覧:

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
