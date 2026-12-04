# SanshiBio.net — SEO / AIO Pillar + Cluster Plan

Date: 2026-12-04  
Scope: missing pillar and cluster content for Chinese-first SEO and AI answer engines.  
Related audit: `docs/content-audit-2026-12-04.md`

## 1. Current content map

Existing service/commercial pages:

```text
/flight-ability/         flight-ability gene testing
/virus-detection/        pathogen PCR testing
/paternity/              paternity testing
/products/               equipment and reagent products
/services/               testing services
/international-sample-shipping/
/regulatory-scope/
```

Blog categories:

```text
检测指南       18
病毒防控       16
飞行能力基因   10
血统鉴定        7
育种选配        2
```

The article library is large enough to support hubs, but the site lacks strong **pillar pages** that explain the whole decision, and lacks **cluster navigation** that connects related articles into a coherent path. The weakest category is 育种选配 with only two articles.

## 2. Pillar pages

### P0 — build/upgrade first

| Pillar | URL | Search intent | Current gap | Target |
|---|---|---|---|---|
| 赛鸽飞行能力基因检测 | `/flight-ability/` | 哪些基因影响飞行、怎么测、报告怎么读 | page exists but is not a full decision hub | 2,500–3,500 CJK chars; 8–10 H2; comparison table; FAQ; links to 10 gene articles |
| 赛鸽病毒与病原检测 | `/virus-detection/` | 病原 panel、症状、采样、报告 | page exists but does not organize 16 disease articles | 2,800–3,800 CJK chars; pathogen matrix; sample-type table; FAQ; links to 10 pathogen articles |
| 赛鸽亲子鉴定 | `/paternity/` | 亲子鉴定怎么做、多少钱、样本、报告 | page exists; needs decision depth | 2,200–3,000 CJK chars; sample/pricing/report sections; 6–8 cluster links |
| 检测服务与送检流程 | `/services/` | 送什么、怎么送、多久出结果 | service page is short and transactional | 2,000–2,800 CJK chars; 5-step process; sample rejection table; FAQ |
| 实验室设备与试剂 | `/products/` | 建实验室要买什么、成本多少 | product page is a catalogue, not a buying guide | 2,500–3,500 CJK chars; 3 budget tiers; equipment/reagent map; FAQ |

### P1 — new hubs

| Pillar | URL | Why it is needed |
|---|---|---|
| 赛鸽育种选配 | `/breeding/` | only 2 articles; high commercial value; connects gene tests to pairing decisions |
| 鸽舍生物安全与防疫 | `/biosecurity/` | 16 virus-control articles exist but no single entry point |
| 国际样本送检与合规 | `/international-sample-shipping/` | cross-border sample logistics needs a decision hub, not only a policy page |

## 3. Cluster pages

A cluster is a focused comparison/decision page that links back to one pillar and 2–4 supporting articles.

### Flight-ability cluster

| Cluster | Parent | Primary articles |
|---|---|---|
| LDHA 耐力基因 | `/flight-ability/` | `/blog/ldha-endurance-gene/` |
| DRD4 归巢基因 | `/flight-ability/` | `/blog/drd4-homing-gene/` |
| CRY1 导航基因 | `/flight-ability/` | `/blog/cry1-navigation-gene/` |
| F-KER 羽质基因 | `/flight-ability/` | `/blog/f-ker-feather-gene/` |
| MSTN 肌肉基因 | `/flight-ability/` | `/blog/mstn-muscle-gene/` |
| LRP8/GSR/CASK 组合 | `/flight-ability/` | `/blog/lrp8-gsr-cask-genes/` |
| 多基因组合的边界 | `/flight-ability/` | `/blog/gene-interactions-polygenic-limits/` |
| 基因检测值与育种价值 | `/flight-ability/` | `/blog/gene-test-breeding-value/` |

### Virus / pathogen cluster

| Cluster | Parent | Primary articles |
|---|---|---|
| 圆环病毒与腺病毒 | `/virus-detection/` | `/blog/pigeon-circovirus-adenovirus/` |
| 鸽痘、疱疹、轮状病毒 | `/virus-detection/` | `/blog/pigeon-pox-herpes-rotavirus/` |
| 新城疫 | `/virus-detection/` | `/blog/newcastle-disease-control/` |
| 禽流感筛查 | `/virus-detection/` | `/blog/avian-influenza-screening/` |
| 支原体 | `/virus-detection/` | `/blog/mycoplasma-detection/` |
| 衣原体 | `/virus-detection/` | `/blog/chlamydia-psittaci-control/` |
| 沙门氏菌 | `/virus-detection/` | `/blog/salmonella-paratyphoid/` |
| 毛滴虫与念珠菌 | `/virus-detection/` | `/blog/trichomonas-candida-control/` |
| 绿便鉴别 | `/virus-detection/` | `/blog/green-droppings/` |
| 消瘦鉴别 | `/virus-detection/` | `/blog/pigeon-weight-loss/` |

### Paternity / breeding cluster

| Cluster | Parent | Primary articles |
|---|---|---|
| 亲子鉴定费用 | `/paternity/` | `/blog/paternity-cost/` |
| 亲子鉴定样本 | `/paternity/` | `/blog/sample-collection-guide/` |
| 亲子鉴定报告 | `/paternity/` | `/blog/test-report-interpretation/` |
| 公母鉴定 | `/paternity/` | `/blog/pigeon-sex-identification/` |
| 基因身份证 | `/breeding/` | `/blog/gene-id-card-guide/` |
| 按基因型配对 | `/breeding/` | `/blog/pairing-by-genotype/` |
| 近交与遗传多样性 | `/breeding/` | `/blog/inbreeding-genetic-diversity/` |
| 多基因限制 | `/breeding/` | `/blog/gene-interactions-polygenic-limits/` |

### Testing / lab / biosecurity cluster

| Cluster | Parent | Primary articles |
|---|---|---|
| 采样与送样 | `/services/` | `/blog/sample-collection-guide/`, `/blog/sample-rejection-quality/` |
| qPCR 原理与 Ct 值 | `/services/` | `/blog/qpcr-principle/` |
| 假阴性与假阳性 | `/services/` | `/blog/false-negative-false-positive/` |
| 报告解读 | `/services/` | `/blog/test-report-interpretation/` |
| 实验室建设三档 | `/products/` | `/blog/lab-setup-tiers/`, `/blog/lab-equipment-guide/` |
| 设备与试剂成本 | `/products/` | `/blog/gene-test-equipment-cost/`, `/blog/reagent-kit-overview/` |
| 鸽舍生物安全三道门 | `/biosecurity/` | `/blog/pigeon-biosecurity-quarantine/` |
| 疫苗程序 | `/biosecurity/` | `/blog/pigeon-vaccination-schedule/` |
| 国际样本送检 | `/international-sample-shipping/` | `/blog/shipping-customs-duties-guide/` if present |

## 4. Required page template

Every pillar and cluster should use the same AIO-ready structure:

```text
Answer-first paragraph (120–180 CJK chars or 80–120 English words)
Key facts table
What this test/decision is
How to choose / how to read it
Sample or workflow
Common mistakes
FAQ (3–5 visible Q&A)
Related clusters (6–10 links)
Sources (3–6 external + 2–4 internal)
```

Schema:

- Pillar: `CollectionPage` + `FAQPage` + `BreadcrumbList`
- Cluster: `Article` or `WebPage` + `FAQPage` + `BreadcrumbList`
- Service page: `Service` + `FAQPage`
- Add `inLanguage` and reciprocal `hreflang` for Chinese/English
- Keep the Markdown mirror and `llms.txt` entry for every new page

## 5. Internal linking map

```text
Home
 ├─ /flight-ability/ → 8 gene clusters → gene articles
 ├─ /virus-detection/ → 10 pathogen clusters → disease articles
 ├─ /paternity/ → 4 paternity clusters
 ├─ /breeding/ → 4 breeding clusters
 ├─ /services/ → sample/qPCR/report clusters
 ├─ /products/ → lab setup/reagent clusters
 └─ /biosecurity/ → quarantine/vaccination clusters
```

Every cluster must link:

1. up to its pillar,
2. sideways to 2–3 sibling clusters,
3. down to 2–4 supporting articles,
4. to one conversion page (`/contact/` or `/services/`).

## 6. Production order — 8 weeks

### Week 1–2

```text
/flight-ability/ upgrade
/virus-detection/ upgrade
5 flight-gene clusters
```

### Week 3–4

```text
/paternity/ upgrade
/services/ upgrade
5 pathogen clusters
4 paternity clusters
```

### Week 5–6

```text
/breeding/ new hub
/products/ upgrade
4 breeding clusters
4 testing/lab clusters
```

### Week 7–8

```text
/biosecurity/ new hub
/international-sample-shipping/ upgrade
3 biosecurity clusters
final internal-link and hreflang audit
```

## 7. Acceptance criteria

```text
Pillar: 2,000–3,800 CJK chars / 1,200–2,000 English words
Cluster: 600–1,200 CJK chars / 500–900 English words
H2: pillar 6–10, cluster 4–6
FAQ: 3–5 visible Q&A
Internal links: 6–10
Sources: 3–6 external
Schema: page type + FAQPage + BreadcrumbList
AIO: answer-first, table, Markdown mirror, llms.txt entry
No page under 300 rendered words
No duplicate cluster with the same search intent
```

## 8. Biggest gaps

```text
1. /breeding/ does not exist
2. /biosecurity/ does not exist
3. /flight-ability/ and /virus-detection/ are service pages, not decision hubs
4. 53 Chinese articles have no category-level navigation except the blog index
5. 育种选配 has only 2 articles, far below the other categories
```

The first two pages to build should be:

```text
/flight-ability/     upgraded to the gene-testing decision hub
/virus-detection/    upgraded to the pathogen-testing decision hub
```

Those two hubs unlock most of the existing 53-article library and give the site a credible SEO/AIO structure without publishing more thin articles.
