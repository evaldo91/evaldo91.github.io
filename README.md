# Portfólio — Evaldo Butzke

Site pessoal e portfólio de **Evaldo Butzke**, Software Developer back-end.
Publicado em **[butzke.tech](https://butzke.tech/)** via GitHub Pages (repositório `evaldo91.github.io`).

## Páginas

- `index.html` — apresentação, fatos profissionais, stack técnica, projetos em destaque e contato.
- `projetos.html` — vitrine de projetos com filtros por tecnologia e links para código e demonstrações.
- `admin.html` — ferramenta local (não indexada) que gera o HTML de novos cards de projeto.

## Projetos em destaque

| Projeto | Tecnologias | Links |
| --- | --- | --- |
| **SignFlow** — gerador de assinaturas de e-mail com identidade visual própria, pré-visualização em tempo real e backend opcional em Node.js + Docker (LGPD) | Node.js, Docker, API REST | [App](https://butzke.tech/Singflow/) · [Código](https://github.com/evaldo91/Singflow) |
| **Conversor de Moedas** — desafio ONE (Alura/Oracle) que consome API de cotações em tempo real | Java 21, CLI, API REST | [Código](https://github.com/evaldo91/challenge-conversor-de-moedas) |

## Stack do site

- HTML5 semântico, CSS moderno (custom properties, grid, `clamp()`, `aspect-ratio`) e JavaScript leve — sem frameworks.
- Fontes **Fraunces** e **Manrope** embarcadas em `src/fonts/` (SIL OFL), sem requisições a CDNs.
- Ícones SVG inline; nenhuma dependência externa em tempo de execução.
- Acessibilidade: navegação por teclado, `aria-*`, link para pular ao conteúdo e suporte a `prefers-reduced-motion`.
- Layout responsivo de telas pequenas (≈360px) a monitores grandes.

## Estrutura

```text
.
├── index.html                  # Sobre / página inicial
├── projetos.html               # Portfólio com filtros
├── admin.html                  # Gerador local de cards (noindex)
├── CNAME                       # Domínio customizado (butzke.tech)
├── VERSION                     # Versão atual do site
└── src/
    ├── fonts/                  # Fraunces + Manrope (WOFF2) e licenças OFL
    ├── img/                    # Retrato, capturas dos projetos, favicon
    └── styles/
        ├── main.css            # Tokens, tipografia e componentes compartilhados
        ├── index.css           # Hero, sobre, stack e contato
        └── projetos.css        # Cabeçalho, filtros e grade de projetos
```

## Rodando localmente

```bash
python3 -m http.server 8080
# abra http://localhost:8080
```

## Como adicionar um projeto

1. Salve a captura de tela em `src/img/`.
2. (Opcional) Abra `admin.html` no navegador e preencha o formulário para gerar o bloco HTML do card.
3. Cole o `<article class="project-card">` dentro de `#projectGrid` em `projetos.html` (e, se quiser, em `index.html`).
4. Ajuste `data-tags` com as mesmas palavras-chave dos botões de filtro (`java`, `cli`, `api`, `node`, `docker`, …) e atualize a contagem inicial em `#projectsCount`.

## Deploy

O GitHub Pages publica automaticamente a branch `main` a cada push. O domínio `butzke.tech` é configurado pelo arquivo `CNAME`.
