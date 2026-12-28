# xeries.tech

Public front door for [xeries](https://github.com/xeries-labs/xeries), time series explainability for forecasting.

- [https://xeries.tech](https://xeries.tech) is this page.
- [https://docs.xeries.tech](https://docs.xeries.tech) is the manual.
- [https://github.com/xeries-labs/xeries](https://github.com/xeries-labs/xeries) is the source.
- [https://pypi.org/project/xeries/](https://pypi.org/project/xeries/) is the package.

The site is one static page, published by GitHub Actions (`actions/upload-pages-artifact` and `actions/deploy-pages`). Until the apex domain is attached in the repository Pages settings, the same page is served at [https://xeries-labs.github.io/](https://xeries-labs.github.io/).

This repository has no `CNAME` file. Actions publishing ignores that file. Attach the domain in repository settings after DNS and the GitHub domain check are in place. Do not set the custom domain from this README.

## DNS for xeries.tech

Add these records at the DNS host for `xeries.tech`.

| Type | Name | Value |
| --- | --- | --- |
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| AAAA | `@` | `2606:50c0:8000::153` |
| AAAA | `@` | `2606:50c0:8001::153` |
| AAAA | `@` | `2606:50c0:8002::153` |
| AAAA | `@` | `2606:50c0:8003::153` |
| CNAME | `www` | `xeries-labs.github.io` |
| CNAME | `docs` | `xeries-labs.github.io` |

For organization domain verification, add a TXT record at `_github-pages-challenge-xeries-labs.xeries.tech`. The value is the token GitHub shows when the xeries-labs organization verifies `xeries.tech`. Copy that token from the GitHub verification screen. It is not stored in this repository.
