# DevLinks

**Página pessoal de links** (link-in-bio) de **Ademir Thiago Sandrini** — um único endereço que reúne portfólio, currículo e redes sociais, com tema claro e escuro alternável e layout totalmente responsivo.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Responsive](https://img.shields.io/badge/Responsive-Yes-2ea44f?style=flat-square)

> **English version:** A responsive personal links page (avatar, portfolio, résumé and social icons) with a light/dark theme toggle, built with semantic HTML, organized CSS variables and vanilla JavaScript.

---

## 🔗 https://ademirsandrini.website/

- **GitHub Pages:** `https://ademirsandrini.github.io/DevLinks/`
- Caso um domínio próprio esteja configurado no `CNAME`, substitua o endereço acima pela URL pública.

![Pré-visualização da página](assets/cover.jpg)

## 📋 Sobre o projeto

Desenvolvido durante a formação **Rocketseat (Discover)**, o DevLinks aplica na prática os fundamentos de desenvolvimento front-end: estruturação semântica em HTML, estilização com CSS moderno e interação com JavaScript puro, sem frameworks.

A proposta é servir como cartão de visitas digital: em uma única página, o visitante encontra o perfil, o portfólio, o currículo e os canais de contato, com uma experiência agradável tanto no celular quanto no desktop.

## ✨ Funcionalidades

- **Tema claro/escuro** com botão de alternância animado e imagem do avatar trocada conforme o tema ativo
- **Layout responsivo**, com fundos e espaçamentos adaptados para telas mobile e desktop
- **Lista de links** com estados de hover suaves e transições em CSS
- **Ícones sociais** com abertura em nova aba e atributos de segurança (`rel="noopener noreferrer"`)
- **Carregamento resiliente do avatar**, com cadeia de fallbacks em JavaScript caso uma imagem não seja encontrada
- **Acessibilidade básica**, incluindo `aria-label` no botão de tema e textos alternativos nas imagens

## 🛠️ Tecnologias e práticas

| Camada | O que foi aplicado |
| --- | --- |
| **HTML5** | Estrutura semântica, metadados, links externos seguros e textos alternativos |
| **CSS3** | Variáveis de tema, `flexbox`, media queries, `backdrop-filter`, pseudo-elementos e animações |
| **JavaScript (vanilla)** | Alternância de tema, manipulação de classes e fallback de carregamento de imagens |
| **Ferramentas** | Prettier e Husky para padronização e qualidade do código |

Bibliotecas externas apenas para recursos visuais: **Ionicons** (ícones) e fonte **Inter** (Google Fonts), carregados por CDN.

## ▶️ Como executar localmente

O projeto não exige instalação de dependências:

```bash
# 1. Clone o repositório
git clone https://github.com/ademirsandrini/DevLinks.git

# 2. Acesse a pasta
cd DevLinks

# 3. Abra o arquivo index.html em qualquer navegador
```

## 📁 Estrutura de arquivos

```
DevLinks/
├── index.html        # Estrutura e conteúdo da página
├── style.css         # Estilos, variáveis de tema e responsividade
├── script.js         # Troca de tema e lógica do avatar
└── assets/           # Imagens, avatares, fundos e ícones
    ├── cover.jpg
    ├── avatar.png / avatar.jpg
    ├── avatar-light.png / avatar-light.jpg
    ├── bg-mobile.jpg / bg-mobile-light.jpg
    ├── bg-desktop.jpg / bg-desktop-light.jpg
    ├── moon-stars.svg
    └── sun.svg
```

## 🎨 Como personalizar

- **Avatar do tema escuro:** `assets/avatar.png` ou `assets/avatar.jpg`
- **Avatar do tema claro:** `assets/avatar-light.png` ou `assets/avatar-light.jpg`
- **Capa do README:** substitua `assets/cover.jpg` mantendo o mesmo nome
- **Links e redes sociais:** edite a lista e a seção de ícones diretamente em `index.html`

## 🤝 Contribuição

Pull requests são bem-vindos. Para colaborar: faça um fork, crie uma branch com sua alteração, teste localmente e abra um PR descrevendo o que foi modificado e o motivo.

## 📄 Licença

Distribuído sob a licença **MIT** — utilize, estude e adapte o projeto conforme necessário, mantendo os créditos ao autor.

## 👤 Autor

**Ademir Thiago Sandrini** — Desenvolvedor front-end em formação

- GitHub: [@ademirsandrini](https://github.com/ademirsandrini)
- LinkedIn: [in/ademir-thiago-sandrini](https://www.linkedin.com/in/ademir-thiago-sandrini-2984454a/)
- Instagram: [@ademirsandrini](https://www.instagram.com/ademirsandrini/)

---

🖥️ Projeto desenvolvido com acompanhamento da [Rocketseat](https://www.rocketseat.com.br/).

