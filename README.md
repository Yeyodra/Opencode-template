# opencode-agents

Custom agents untuk OpenCode.

## Setup Setelah Factory Reset

### 1. Clone repo ke folder OpenCode config:

```bash
git clone https://github.com/Yeyodra/opencode-agents.git
```

Lalu copy folder `agent/` ke `C:\Users\Hanni\.config\opencode\agent\`

### 2. Buat reference.docx untuk styling

Buat file `D:\Kampus\S5\LAB\reference.docx` dengan styling:

| Style | Setting |
|-------|---------|
| Normal | Times New Roman 12pt, Justify, Spasi 1.5 |
| Strong | Times New Roman 14pt, Bold |

Cara edit di Word:
1. Buat dokumen baru
2. Ctrl+Alt+Shift+S (Styles pane)
3. Klik kanan "Normal" → Modify → Times New Roman, 12pt, Justify
4. Klik kanan "Strong" → Modify → Times New Roman, 14pt, Bold
5. Save sebagai `reference.docx`

### 3. Setup MCP di opencode.json

File: `C:\Users\Hanni\.config\opencode\opencode.json`

```json
{
  "mcp": {
    "servers": {
      "pdf-reader": {
        "command": "npx",
        "args": ["-y", "@anthropic/mcp-pdf-reader"]
      },
      "pandoc": {
        "command": "npx",
        "args": ["-y", "@anthropic/mcp-pandoc"]
      }
    }
  }
}
```

## Agents

### laporan-praktikum

Generate laporan akhir praktikum dari kode.

**Trigger:** `/laporan-praktikum` atau "buatkan LA dari kode ini"

**Input:** Path ke file kode

**Output:** 
- LISTING (kosong - screenshot sendiri)
- LOGIKA (code + penjelasan)
- OUTPUT (kosong - screenshot sendiri)

## User Info

```
Nama: Nazril Bintang Pratama
NPM: 51423096
Kelas: 3IA21
Universitas: Gunadarma
```