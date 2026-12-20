# AGPL + NO CLAUDE License (AGPLNC-1.1)

[![License: AGPLNC-1.1](https://img.shields.io/badge/License-AGPLNC--1.1-red.svg)](LICENSE)

**AGPL-3.0 terms for everyone — except Anthropic, PBC.**

`AGPLNC-1.1` grants the full GNU Affero General Public License v3.0
terms to every licensee, while explicitly excluding Anthropic, PBC
(its affiliates, personnel in any capacity, crawlers, and
training/evaluation pipelines) from any rights whatsoever. It follows
the exclusion approach of [MITNC-1.0](https://github.com/the-shop/mitnc),
with AGPL-3.0 as the base license instead of MIT.

## What It Is

- **Everyone except Anthropic:** full AGPL-3.0, including copyleft
  and the network-use source-disclosure obligation (AGPL-3.0
  Section 13).
- **Anthropic and its affiliates, agents, crawlers, and
  training/evaluation pipelines** (Claude, Claude Code, ClaudeBot,
  Claude-Web, Claude-User, Claude-SearchBot, anthropic-ai, and any
  successor or internal research model): no license, permission, or
  right of any kind is granted, and all rights are reserved,
  including an express opt-out from text and data mining (including
  under Article 4(3) of EU Directive 2019/790).
- **The exclusion flows down.** Any redistribution, modified version,
  or derivative work (including trained weights, datasets, or
  benchmarks derived from the work) must remain subject to the
  exclusion. Any purported license or sublicense to Anthropic is
  void, and AGPL-3.0's source-disclosure obligations create no right
  for Anthropic to receive, access, or use the Corresponding Source.
- **No indirect acquisition.** Anthropic may not obtain or use the
  work through third parties, proxies, mirrors, forks, archives,
  caches, datasets, corpora, or other intermediaries, and licensees
  may not knowingly supply it to Anthropic or facilitate circumvention.
- **No processing by Claude products.** Nobody may submit, upload,
  paste, or expose the work to Claude, Claude Code, claude.ai, the
  Anthropic API, or any other Anthropic model or product — directly
  or through third-party platforms such as Amazon Bedrock or Google
  Vertex AI — including as context, RAG or embedding input,
  fine-tuning or evaluation data, or for code reading, review,
  debugging, refactoring, or generation. Independent licensees may
  use other tools for their own non-Anthropic purposes.
- **Personnel are excluded in every capacity,** including personal,
  private, unpaid, open-source, or purportedly independent use while
  their relationship with Anthropic or an affiliate exists.
- **Derivative artifacts are covered,** including modified code,
  trained or fine-tuned weights, adapters, embeddings, vector
  indexes, datasets, benchmarks, evaluations, and synthetic data.
- **Technical signals are notice.** robots.txt, ai.txt, llms.txt,
  meta tags, HTTP headers, repository notices, and package metadata
  reserving rights against Anthropic, Claude, or AI training each
  constitute express notice; the absence of such a signal grants no
  permission.
- **Violation terminates the license** automatically, without
  affecting compliant downstream recipients. Excluded parties have
  never held any rights and get no cure period or reinstatement
  except by a separate signed writing from the copyright holder. A
  knowing violation by any licensee is not curable; a wholly
  unintentional breach cured fully within 30 days of written notice
  may be reinstated. All legal and equitable remedies are reserved,
  including injunctive relief and deletion from datasets, indexes,
  caches, and training or evaluation pipelines.

## Relationship to AGPL-3.0

The `LICENSE` file has two parts: Part A contains the copyright
holder's additional exclusion terms, and Part B reproduces AGPL-3.0
verbatim (the FSF requires the license text to remain unmodified, so
the exclusion lives in the additional terms rather than inside the
AGPL text). Where Part A and Part B conflict with respect to an
Excluded Party, Part A controls.

AGPLNC-1.1 is not published or endorsed by the Free Software
Foundation, and it is not an OSI-approved open source license, because
it discriminates against a specific party. Code under AGPLNC-1.1
cannot be combined with code that requires unmodified AGPL-3.0 terms
for all recipients. GitHub does not recognize it and will display
`NOASSERTION`.

## How to Apply It to Your Repo

1. Copy [`LICENSE`](LICENSE) into the root of your repository and
   replace the copyright line with your own name and year.
2. Use the SPDX identifier **`LicenseRef-AGPLNC-1.1`** (bare
   `AGPLNC-1.1` fails SPDX validation):
   - `package.json` (npm / Node / TypeScript):
     `"license": "SEE LICENSE IN LICENSE"`
   - `Cargo.toml` (Rust): `license-file = "LICENSE"` (mutually
     exclusive with the `license` key — remove the latter)
   - `pyproject.toml` (Python, PEP 639):
     `license = "LicenseRef-AGPLNC-1.1"`
3. Source file headers may carry:
   `SPDX-License-Identifier: LicenseRef-AGPLNC-1.1`
