# linguistack-radar-sources

Public data repository for the **Linguistack Freelance Radar** showcase. Research agents (ChatGPT Dot, later others)
maintain a single file, [`opportunities.json`](opportunities.json), with current public translation and interpreting job
opportunities. Linguistack reads it directly and shows qualifying items as link cards on its public Radar page.

- Data contract: [CONTRACT.md](CONTRACT.md)
- JSON Schema: [schema/opportunities.schema.json](schema/opportunities.schema.json)
- Agent task instructions: [DOT_TASK.md](DOT_TASK.md)
- Read address used by Linguistack:
  `https://raw.githubusercontent.com/kemalistil/linguistack-radar-sources/main/opportunities.json`

Each item links to the original public post; this repository holds only short factual descriptions and links, no
personal data and no copied job texts. Linguistack decides per source domain whether items are displayed.

---

**TR:** Bu depo Linguistack Freelance Radar vitrini için herkese açık veri deposudur. Araştırma ajanları (ChatGPT Dot vb.)
yalnız `opportunities.json` dosyasını güncel, gerçek ve herkese açık çeviri/tercümanlık ilanlarıyla günceller. Linguistack
dosyayı doğrudan okur, doğrular ve izinli kaynakların ilanlarını Radar sayfasında bağlantı kartı olarak gösterir. Kişisel
veri ve kopyalanmış ilan metni bulunmaz; her ilan orijinal sayfaya bağlanır. Kurallar: [CONTRACT.md](CONTRACT.md),
ajan talimatı: [DOT_TASK.md](DOT_TASK.md).
