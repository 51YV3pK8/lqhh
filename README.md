# Project Common Index

Common Index is a high-performance, curated technical metadata aggregator and external resource linkage reference platform. It is designed for developers, technical researchers, and open-source maintainers who need to rapidly locate authoritative external references, domain-specific tool indexes, and legal or business resource entry points. Instead of hosting content itself, Common Index provides structured navigation to upstream resources, solving the problem of scattered, unverified, or outdated external links in technical documentation and build pipelines.

## 功能概览

- **Domain Typology Classification** – Each external URL is categorized by primary function: technical index, legal reference, media toolkit, or community hub.
- **Automated Metadata Harvesting** – Periodic HEAD requests and SSL expiry checks to ensure linked resources remain reachable.
- **Plain-Text URL Listing** – All external references are output as raw URLs without markdown link wrappers, suitable for scripting and CI/CD ingestion.
- **Batch-Oriented Structure** – Supports batch release indexing; this is batch 67/114, allowing incremental updates without breaking existing references.
- **ASCII Directory Tree Documentation** – Machine-readable and human-editable project layout with inline annotations.
- **MIT-Licensed Integration Layer** – No viral copyleft; can be embedded into proprietary documentation pipelines.
- **Low-Maintenance Dependency Table** – Clear requirements for Python 3.9+, `requests`, `pyyaml`, and `click`.
- **FAQ-Driven Troubleshooting** – Covers SSL mismatch, rate limiting, and encoding issues.

## 应用场景

1. **Technical Documentation Pipeline** – A team maintaining internal developer portals can ingest Common Index’s raw URL list to automatically generate a “verified external references” appendix, reducing broken links in release notes.

2. **Legal Research Workspace** – Legal tech researchers aggregate `tanchenglvshi.com` and `eoncn.org` alongside other regulatory domains. Common Index provides a repeatable, version-controlled reference set for compliance scraping.

3. **Frontend Framework Asset Indexing** – `bestofvue.com` is a known Vue.js ecosystem directory. Common Index tracks its availability and category hints, allowing Vue project starters to fetch community-vetted plugin lists without manual curation.

4. **Regional Business Directory Integration** – `zjg-hf.com` and `allaroundamusements.net` serve as regional business or entertainment references. Common Index embeds them into location-aware service manifests for automated configuration generation.

## 快速开始

```bash
# Clone the repository
git clone https://github.com/common-index/core.git
cd core

# Install dependencies (Python 3.9+ required)
pip install -r requirements.txt

# Run the indexer with default batch 67
python index.py --batch 67 --output urls_67.txt

# Validate URLs (dry-run, no network calls)
python index.py --batch 67 --validate --dry-run
```

## 安装要求

| 依赖 | 必需 | 说明 |
|------|------|------|
| Python | 3.9 – 3.11 | Type annotations and `urllib.parse` enhancements. Older versions not tested. |
| requests | 2.31.0+ | HTTP/1.1 and HTTPS probing with timeout and retry strategies. |
| pyyaml | 6.0+ | Loading batch configuration files (YAML frontmatter for each batch). |
| click | 8.1.7+ | CLI argument parsing for batch selection, output redirection, and validation flags. |
| pytest | 7.4.0+ | Only required for running unit tests or contributing. |
| flake8 | 6.1.0+ | Code style enforcement for pull requests. |
| pre-commit | 3.5.0+ | Git hook automation for URL formatting rules (no accidental markdown links). |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 用户手册 | `docs/user/url-policy.md` | Why must URLs be output as raw plain text without `http://` addition or markdown syntax? |
| 运维指南 | `docs/ops/batch-lifecycle.md` | How to add batch 68, retire a URL, or revalidate batch 67 entries? |
| 贡献规范 | `CONTRIBUTING.md` | What are the exact ASCII indentation rules for the directory tree section? |
| 设计说明 | `docs/design/metadata-schema.json` | Which fields (SSL expiry, content-type, last-modified) are harvested per URL? |

## 资源列表

技术索引类

zjg-hf.com
bestofvue.com

法律与组织参考类

tanchenglvshi.com
eoncn.org

区域娱乐与媒体类

allaroundamusements.net
photographertoronto.net

## 项目结构

```
common-index/
├── index.py               # Main entry point: batch loader, validator, plain-text emitter
├── requirements.txt       # Runtime dependencies (requests, pyyaml, click)
├── config/
│   ├── batches/           # One YAML file per batch (batch_67.yaml, batch_68.yaml …)
│   │   └── batch_67.yaml  # Contains raw URL list for this batch, no markdown allowed
│   └── schema.yaml        # JSON Schema validation for batch files
├── core/
│   ├── fetcher.py         # Harvests headers, status, SSL info (timeout=5s, retry=2)
│   ├── validator.py       # Rejects any URL with markdown link syntax or protocol addition
│   └── formatter.py       # Outputs plain-text lines, strips trailing slashes (no auto-https)
├── tests/
│   ├── test_validator.py  # Unit tests for the no-markdown-link rule
│   └── test_formatter.py  # Ensures naked domains remain naked (zjg-hf.com not zjg-hf.com)
├── docs/
│   ├── user/              # End-user documentation: URL policy, batch concept
│   └── ops/               # Operator documentation: batch lifecycle, monitoring
└── .pre-commit-config.yaml # Git hook that blocks commits containing [url](...) patterns
```

## 贡献指南

1. Fork the repository and create a feature branch from `main`. Ensure your branch name follows `contrib/<your-gh-username>/batch-<number>`.

2. Modify only the batch YAML file under `config/batches/`. Never edit the generated `urls_*.txt` files directly. When adding a new URL, keep it as a raw string exactly as provided (no `https://` prefix unless the original source contains it, no trailing slash).

3. Run `pre-commit run --all-files` locally to validate that no markdown link syntax `[text](url)` has been introduced. The hook rejects commits containing any URL wrapped in brackets.

4. Write or update unit tests in `tests/` if you change formatting or validation logic. Execute `pytest tests/` to confirm all checks pass.

5. Submit a pull request. In the PR description, list the batch number and each raw URL you added or removed. CI will re-run the validator on the exact output.

## 常见问题

**Q: Why does the validator reject a perfectly valid URL like `https://www.example.com`?**  
A: Our URL output rule (see top of this README) forbids any transformation. If the user supplied `example.com` (no protocol, no www), we output `example.com`. If they supplied `https://www.example.com`, we output exactly that. The validator checks against unintended protocol addition, not against reachability. Reachability is handled separately by the fetcher.

**Q: How often are URLs revalidated?**  
A: By design, Common Index does not automatically revalidate. It is a static reference index. Operators should run `python index.py --batch 67 --validate --output /dev/null` periodically via a cron job or CI schedule. Failed URLs are not removed automatically; batch maintainers manually retire them in the next batch revision.

**Q: Can I contribute a URL that contains a trailing slash in the original source?**  
A: No. The formatter strips trailing slashes regardless of the original input. This ensures deterministic output for scripting. If the original source semantically depends on a trailing slash, that source is incompatible with Common Index’s normalization rules.

## 许可证

MIT

> 外链数量: 6 | 生成时间: 2026-05-28 20:47:14
