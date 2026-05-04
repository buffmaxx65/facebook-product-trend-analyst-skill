# Facebook Product Trend Analyst — OpenClaw Skill

Skill **OpenClaw / AgentSkills-compatible** untuk menganalisa produk yang berpotensi trend dan cocok dipromosikan lewat Facebook affiliate marketing.

## Fungsi utama

- Menemukan kandidat produk affiliate yang relevan untuk Facebook
- Menghubungkan produk dengan tren, pain point, event, dan algoritma Facebook
- Membuat skor awal potensi produk
- Memberi brief untuk scraper, scorer, copywriter, reviewer, dan publisher

## Persyaratan

- [OpenClaw](https://openclaw.ai) terinstall (`npm install -g openclaw@latest`)
- Node.js 22.16+ (rekomendasi: Node 24)

## Cara install

```bash
git clone https://github.com/buffmaxx65/facebook-product-trend-analyst-skill \
  ~/.openclaw/skills/facebook-product-trend-analyst
```

Atau:

```bash
curl -fsSL https://raw.githubusercontent.com/buffmaxx65/facebook-product-trend-analyst-skill/main/install.sh | bash
```

Periksa isi `install.sh` sebelum dieksekusi.

## Cara pakai

```bash
openclaw agent --message "Analisa 10 produk affiliate yang berpotensi ramai di Facebook minggu ini"
```

Contoh prompt lain ada di `examples/prompts.md`.

## Output

Output berisi:

1. Ringkasan tren
2. Kandidat produk
3. Prioritas produk
4. Brief untuk agent berikutnya

## Struktur repo

```text
facebook-product-trend-analyst-skill/
├── SKILL.md
├── README.md
├── LICENSE
├── install.sh
└── examples/
    ├── prompts.md
    └── output-sample.md
```

## Lisensi

[MIT](LICENSE)
