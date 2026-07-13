# 📚 Aprendizados - Desenvolvimento Web

Este arquivo reúne os principais conceitos que aprendi durante meus estudos de desenvolvimento web e a construção do projeto **FitFlow**.

---

# 🌐 HTML

## Aprendizado #001

### Quando usar `<a>` e `<button>`?

Use `<a>` quando o usuário for navegar para:

- outra página;
- outra seção da mesma página;
- outro site.

Exemplos:

```html
<a href="#contato">Contato</a>

<a href="https://github.com/">GitHub</a>
```

Use `<button>` quando o clique executar uma ação na própria página.

Exemplos:

- enviar um formulário;
- abrir um menu;
- abrir um modal;
- executar JavaScript.

---

## Estruturas HTML que já utilizei

- `<header>`
- `<nav>`
- `<main>`
- `<section>`
- `<div>`
- `<footer>`
- `<h1>` até `<h4>`
- `<p>`
- `<ul>`
- `<li>`
- `<a>`
- `<img>`
- `<form>`
- `<input>`
- `<textarea>`
- `<button>`

---

# 🎨 CSS

## Aprendizado #002

### O que é `display: flex`?

É uma das propriedades mais utilizadas no desenvolvimento web moderno.

Serve para organizar elementos em linha e controlar o posicionamento entre eles.

Por padrão:

```css
display: flex;
```

organiza os elementos na horizontal.

Caso seja necessário empilhá-los:

```css
flex-direction: column;
```

---

### O que faz `justify-content: space-between`?

Empurra o primeiro elemento para a esquerda, o último para a direita e distribui o espaço entre eles.

Muito utilizado em menus.

---

### O que faz `align-items: center`?

Alinha os elementos verticalmente.

Muito utilizado junto com Flexbox.

---

### O que é `padding`?

Padding é o espaço interno de um elemento.

Exemplo:

```css
padding: 20px 80px;
```

20px → espaço em cima e embaixo.

80px → espaço nas laterais.

---

### O que é `margin`?

Margin é o espaço externo do elemento.

Resumo:

- Padding → espaço por dentro.
- Margin → espaço por fora.

---

### O que é `:hover`?

É um pseudoestado.

Quando o usuário passa o mouse sobre um elemento, o CSS definido em `:hover` é aplicado.

Exemplo:

```css
.btn:hover {
    background-color: blue;
}
```

---

### Outros pseudoestados

```css
:hover
```

Quando o mouse passa sobre o elemento.

```css
:focus
```

Quando o elemento recebe foco (como um input).

```css
:active
```

Enquanto o usuário está clicando.

---

# 📖 Conceitos

## O que é Hero?

O Hero é a primeira seção que o usuário vê quando entra em um site, sem precisar rolar a página.

É como a "capa" do site.

Seu objetivo é responder rapidamente três perguntas:

**Onde eu estou?**

Exemplo:

> FitFlow, uma academia.

**Por que eu deveria continuar aqui?**

Porque ela oferece estrutura moderna, treinos personalizados e acompanhamento profissional.

**O que eu faço agora?**

Clicar no botão de ação (CTA), como:

> Aula Experimental

Normalmente um Hero contém:

- título principal (`h1`);
- texto de apoio;
- botão de ação;
- imagem ilustrativa.

---

# 🧰 Propriedades CSS que já utilizei

- display
- flex-direction
- justify-content
- align-items
- gap
- width
- height
- margin
- padding
- color
- background-color
- font-size
- font-weight
- line-height
- border
- border-radius
- box-sizing
- text-align
- text-decoration
- list-style
- cursor
- transition
- transform
- box-shadow
- backdrop-filter
- position
- top
- left
- z-index

| Propriedade        | Serve para              |
| ------------------ | ----------------------- |
| `display`          | organizar os elementos  |
| `margin`           | espaço por fora         |
| `padding`          | espaço por dentro       |
| `width`            | largura                 |
| `height`           | altura                  |
| `color`            | cor do texto            |
| `background-color` | cor do fundo            |
| `font-size`        | tamanho da letra        |
| `border-radius`    | arredondar cantos       |
| `transition`       | animação                |
| `transform`        | transformar um elemento |
---

# 🚀 Projeto FitFlow

## Objetivos do projeto

- Praticar HTML semântico.
- Aprender Flexbox.
- Aprender CSS.
- Criar uma Landing Page moderna.
- Organizar melhor o código.
- Aprender responsividade.
- Publicar o projeto no GitHub.

---

# 📝 Diário de Aprendizado

## Dia 1

- Estrutura HTML.
- Navbar.
- Hero.
- Flexbox.

---

## Dia 2

- Botões.
- Hover.
- Imagens.
- Organização do CSS.

---

## Dia 3

- Benefícios.
- Cards.
- Planos.
- Efeito Hover.

---

## Dia 4

- Sobre.
- Depoimentos.
- Contato.
- Footer.
- Responsividade.

---

# 📌 Lembretes

✔ Escrever HTML semântico.

✔ Manter o código organizado.

✔ Comentar quando necessário.

✔ Evitar repetir CSS.

✔ Pensar primeiro na estrutura e depois no visual.

✔ Sempre testar no computador e no celular.

✔ Fazer commits frequentes no GitHub.

---

> "Cada projeto terminado é um passo a mais para me tornar uma desenvolvedora melhor."


