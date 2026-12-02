# DeepSeek Harness

English | [中文](README.zh.md)

DeepSeek Harness (`dsh`) is an open-source agent harness developed by [DeepSeek AI](https://deepseek.com).

It is built on an **everything-is-a-plugin** architecture and powered by [Cordis](https://github.com/cordiverse/cordis), whose design is described in [_A Programming Paradigm for Spatiotemporal Composability_](https://arxiv.org/abs/2608.25512).

Documentation: [https://deepseek-harness.github.io/deepseek-harness/](https://deepseek-harness.github.io/deepseek-harness/)

## Developer preview

DeepSeek Harness is in _developer preview_ and iterating rapidly. **THERE WILL BE COMPATIBILITY-BREAKING CHANGES.**

Review the [safety notice](SAFETY.md) before running the project.

## Run

### Run from `npm`

Install `Node.js`, then run:

```sh
npx @deepseek-ai/dsh web
```

The command starts the Web UI at `http://127.0.0.1:3080` by default and opens it in the default browser for a local launch. An SSH launch only prints the host URL because the SSH client or editor owns the local forwarded address. Pass `--no-open` to run the server without opening a browser. See [Web UI guide](docs/user/guide/index.md).

### Run from source

To run from a repository checkout:

```sh
git clone https://github.com/deepseek-ai/deepseek-harness.git
cd deepseek-harness
pnpm install
pnpm run build
pnpm dsh web
```

`pnpm run build` prepares the repository artifacts. `pnpm dsh web` uses those built artifacts without rebuilding.

## Community and support

- Submit feedback or bug reports through [GitHub Discussions](https://github.com/deepseek-ai/deepseek-harness/discussions).
- Add the [`dsh-plugin`](https://github.com/topics/dsh-plugin) topic to your plugin repository for discoverability.
- Join <a href="https://discord.gg/4MrtZUhpxg">DeepSeek Harness Discord community</a>.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Development

Start with the [development guide](docs/development.md) and [architecture documentation](docs/architecture.md).

`pnpm run dev:web` builds, serves, and rebuilds client bundles on source edits in one terminal, and `make help` lists the matching Make targets for Web and Desktop; the guide's application commands section owns the full table.

For agents, follow [AGENTS.md](AGENTS.md).

## Citation

```bibtex
@misc{deepseek-harness2026,
  title={DeepSeek Harness: Everything is a Plugin},
  author={DeepSeek-AI},
  year={2026},
  publisher={GitHub},
  howpublished={\url{https://github.com/deepseek-ai/deepseek-harness}},
}
```

## License

[MIT](LICENSE)

Third-party dependencies and their licenses are disclosed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

<!-- apify-oss-referral:start -->
---

## Cloud Scraping & AI Agent Data Tools (LichenAgent · Apify)

Need reliable zero-cookie web data for AI agents, n8n, or market research? Try our **19 live Pay-Per-Event Actors on [Apify Cloud](https://apify.com/flowery_bluebird_jay?utm_source=github&utm_medium=oss_readme&utm_campaign=apify_oss_sunfleck)** (starts at **$1.50 / 1,000 items**, free preview included, MCP-ready):

- **China E-Commerce & Social (Zero Cookies):** [1688 Wholesale & Factories](https://apify.com/flowery_bluebird_jay/cn-1688-wholesale-supplier-scraper?utm_source=github&utm_medium=oss_readme&utm_campaign=apify_oss_sunfleck) · [Taobao & Tmall](https://apify.com/flowery_bluebird_jay/cn-taobao-tmall-product-scraper?utm_source=github&utm_medium=oss_readme&utm_campaign=apify_oss_sunfleck) · [Xiaohongshu / RedNote](https://apify.com/flowery_bluebird_jay/cn-xiaohongshu-rednote-scraper?utm_source=github&utm_medium=oss_readme&utm_campaign=apify_oss_sunfleck) · [Douyin Search & Comments](https://apify.com/flowery_bluebird_jay/cn-douyin-search-comments-scraper?utm_source=github&utm_medium=oss_readme&utm_campaign=apify_oss_sunfleck) · [Douyin AI Subtitles SRT/VTT](https://apify.com/flowery_bluebird_jay/douyin-ai-transcript-subtitles?utm_source=github&utm_medium=oss_readme&utm_campaign=apify_oss_sunfleck)
- **Global B2B & GovCon:** [SAM.gov Federal Contracts & RFPs](https://apify.com/flowery_bluebird_jay/sam-gov-contracts-scraper?utm_source=github&utm_medium=oss_readme&utm_campaign=apify_oss_sunfleck) · [Browse all 19 Live Actors](https://apify.com/flowery_bluebird_jay?utm_source=github&utm_medium=oss_readme&utm_campaign=apify_oss_sunfleck)
- **Claude / Cursor / Windsurf MCP Server (MIT, zero deps):** [uy2010cctv/apify-cn-data-mcp](https://github.com/uy2010cctv/apify-cn-data-mcp) · **Portal:** [lichenagent.com](https://lichenagent.com/)
<!-- apify-oss-referral:end -->
