# Flipcheck

> Flashcards interativos de fact-checking para treinar o pensamento crítico sobre desinformação e boatos da internet — projeto desenvolvido para o programa **Start by Alura**.

[Acesse o projeto online](https://dgolaus.github.io/flipcheck/)

---

## Sobre

O **Flipcheck** apresenta manchetes e afirmações populares que circulam na internet. Ao virar cada card — seja passando o mouse no desktop ou tocando no mobile — o usuário descobre se a informação é verdadeira ou falsa, acompanhada de uma explicação objetiva e do link para o site de fact-checking que realizou a verificação.

A proposta é simples: transformar o hábito de checar notícias em algo dinâmico e visualmente envolvente, usando apenas HTML, CSS e um toque de JavaScript — sem frameworks, sem dependências externas.

---

## Funcionalidades

- Efeito **3D de virar carta** com animação suave via `perspective`, `transform` e `backface-visibility`
- Ativação por **hover** (desktop) e **clique/toque** (mobile)
- **Veredicto visual** — verde para ✅ VERDADEIRO, vermelho para ❌ FALSO
- **Links diretos** para os sites de fact-checking originais
- Layout **responsivo** com Flexbox, adaptado para qualquer tela

---

## Cards disponíveis

| # | Tema | Afirmação | Veredicto | Fonte |
|---|------|-----------|-----------|-------|
| 1 | 🏥 Saúde | Chá de erva-doce cura a gripe H1N1 por ter a mesma substância do Tamiflu | ❌ Falso | E-Farsas |
| 2 | 🌍 Geografia | Existe uma floresta gigante de pedras calcárias na China chamada Shilin | ✅ Verdadeiro | Agência Lupa |
| 3 | 🩸 Biologia | Doar sangue engorda ou afina o sangue de forma permanente | ❌ Falso | Aos Fatos |

---

## Tecnologias

- **HTML5** semântico — `<header>`, `<main>`, `<section>`, `<article>`, `<footer>`
- **CSS3** — variáveis CSS, Flexbox, animações 3D, media queries
- **JavaScript** vanilla — toggle de classe `.flipped` para compatibilidade touch

> Nenhum framework ou biblioteca externa foi utilizado. Tudo em um único arquivo `index.html`.

---

## Estrutura do projeto

```
flipcheck/
└── index.html    # HTML, CSS e JS unificados
```

---

## Como visualizar

**Localmente**
1. Clone ou baixe o repositório
2. Abra o `index.html` diretamente no navegador

**Pelo GitHub Pages**
```
https://dgolaus.github.io/flipcheck/
```

---

## Fontes de fact-checking

- [E-Farsas](https://www.e-farsas.com/)
- [Agência Lupa](https://lupa.uol.com.br/)
- [Aos Fatos](https://www.aosfatos.org/)

---

## Autoria

**Douglas Aldrovandi da Silva**
Projeto desenvolvido para o programa **Start by Alura**.

[![GitHub](https://img.shields.io/badge/GitHub-dgolaus-100000?style=flat-square&logo=github&logoColor=white)](https://github.com/dgolaus)
