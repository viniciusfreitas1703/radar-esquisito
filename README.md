# 🔷 Radar de Perfis

Visualizador interativo de status de pessoas com gráfico octogonal (radar chart). Clique em um nome na lista lateral para ver o perfil animado com 8 eixos de competência.

## ✨ Funcionalidades

- Lista de pessoas com avatar, nome e cargo
- Gráfico octogonal animado com 8 eixos de competência
- Cores individuais por pessoa
- Cards de estatísticas com barras de progresso animadas
- Layout responsivo (mobile e desktop)
- Design escuro com grade de fundo sutil

## 🚀 Como usar

### Opção 1 — GitHub Pages (recomendado)

1. Faça fork deste repositório
2. Vá em **Settings → Pages**
3. Em **Source**, selecione a branch `main` e pasta `/ (root)`
4. Acesse a URL gerada (ex: `https://seuusuario.github.io/radar-perfis/`)

### Opção 2 — Rodar localmente

```bash
# Clone o repositório
git clone https://github.com/seuusuario/radar-perfis.git
cd radar-perfis

# Inicie um servidor local (qualquer um funciona)
npx serve .
# ou
python3 -m http.server 8080
```

Abra `http://localhost:8080` no navegador.

> ⚠️ **Não abra o `index.html` direto no navegador** — o JSON é carregado via `fetch`, o que requer um servidor HTTP.

## 📁 Estrutura

```
radar-perfis/
├── index.html          # Página principal
├── css/
│   └── styles.css      # Estilos e tema
├── js/
│   └── app.js          # Lógica do gráfico e interações
├── data/
│   └── people.json     # Dados das pessoas
└── README.md
```

## 👥 Personalizar pessoas

Edite `data/people.json` para adicionar, remover ou alterar pessoas:

```json
{
  "id": 7,
  "name": "Seu Nome",
  "role": "Seu Cargo",
  "avatar": "SN",
  "color": "#FF6B6B",
  "stats": {
    "Técnico": 85,
    "Comunicação": 90,
    "Liderança": 70,
    "Criatividade": 75,
    "Colaboração": 88,
    "Resolução": 80,
    "Adaptabilidade": 77,
    "Produtividade": 92
  }
}
```

- **avatar**: até 2 letras (iniciais)
- **color**: qualquer cor hex
- **stats**: 8 eixos com valores de 0 a 100

## 🛠 Tecnologias

- HTML5 Canvas (gráfico radar feito do zero)
- CSS Grid + Custom Properties
- JavaScript vanilla (sem dependências)
- Google Fonts: Space Grotesk + JetBrains Mono

## 📄 Licença

MIT
