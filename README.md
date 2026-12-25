# <div align="center">Suíte de Ferramentas Offline</div>

<div align="center">

**Uma coleção completa de utilitários locais para trabalho, estudo e desenvolvimento.**

Sem instalação. Sem servidor. Sem dependências externas.

[Abrir o portal](https://lidsilvabr1.github.io/suite-ferramentas-offline/) · [Catálogo](./catalog.json) · [Arquivo original](./favoritos.html)

</div>

<div align="center">
  <img src="./assets/preview.svg" alt="Prévia ilustrativa da Suíte de Ferramentas Offline" width="920">
</div>

<div align="center">

![28 aplicativos](https://img.shields.io/badge/aplicativos-28-22d3ee?style=for-the-badge)
![3 bookmarklets](https://img.shields.io/badge/bookmarklets-3-8b5cf6?style=for-the-badge)
![100% offline](https://img.shields.io/badge/100%25-offline-34d399?style=for-the-badge)
![HTML](https://img.shields.io/badge/HTML-standalone-f97316?style=for-the-badge)

</div>

## ✨ Destaques

| Trabalho e produtividade | Conteúdo e documentos | Desenvolvimento |
| :--- | :--- | :--- |
| Notas e lista de tarefas | Gerador e análise de documentos | JSON, scripts e sandbox |
| Comparador de texto | Manipulação de PDFs | Ferramentas Sec, Calc e Dev |
| Mapas mentais e fluxogramas | Marca d'água e redimensionamento | QR Code e links de conversa |

## 🧰 Principais ferramentas

- **Canivete PDF Local** — unir, dividir e trabalhar com PDFs diretamente no navegador.
- **DevSuite / CalcSuite / SecSuite** — utilitários técnicos para o dia a dia.
- **Player de Aulas** — reproduzir conteúdo de estudo com controles próprios.
- **Gerador de Documentos** — criar documentos a partir de modelos locais.
- **Analisador de E-mail `.eml`** — inspeção de mensagens sem envio a servidores.
- **Comparador de Texto** — encontrar alterações com destaque visual.
- **Sandbox HTML/CSS/JS** — experimentar código em ambiente separado.
- **Gerador de QR Code** — criar QR Codes offline.

## 🚀 Como usar

### Opção 1 — diretamente no navegador

Abra [index.html](./index.html) e navegue pelas ferramentas.

```bash
# Se preferir iniciar um servidor local simples
python3 -m http.server 8000
```

Depois, acesse `http://localhost:8000`.

### Opção 2 — GitHub Pages

Publique a raiz do repositório como página estática. O arquivo `index.html` será o portal principal.

### Bookmarklets

Na página inicial, arraste o botão **Arraste p/ Barra** para a barra de favoritos. Depois, use o bookmarklet em qualquer página.

## 📁 Estrutura

```text
.
├── index.html          # Portal principal e busca
├── favoritos.html      # Favoritos originais em formato HTML
├── catalog.json        # Catálogo com nomes e caminhos
├── assets/
│   └── preview.svg     # Imagem de exemplo usada neste README
├── bookmarklets/
│   ├── calculadora.js
│   ├── extrator.js
│   └── gerar-qrcod.js
└── tools/
    └── 28 aplicativos HTML independentes
```

## 🔒 Privacidade

Os aplicativos foram preparados para funcionar localmente. Sempre que um recurso permitir processamento no navegador, o conteúdo não precisa sair do computador.

## 📄 Licença

Consulte o proprietário do repositório antes de redistribuir ou adaptar o conteúdo.
