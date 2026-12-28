<div align="center">

<img src="docs/brand/banner.svg" alt="Founder's — Aqui, quem decide o seu limite é Você mesmo." width="100%">

<br>

![HTML5](https://img.shields.io/badge/HTML5-0a0a0a?style=for-the-badge&logo=html5&logoColor=d4af37)
![CSS3](https://img.shields.io/badge/CSS3-0a0a0a?style=for-the-badge&logo=css3&logoColor=d4af37)
![JavaScript](https://img.shields.io/badge/JavaScript-0a0a0a?style=for-the-badge&logo=javascript&logoColor=d4af37)
![Sem dependências](https://img.shields.io/badge/depend%C3%AAncias-zero-0a0a0a?style=for-the-badge&labelColor=0a0a0a&color=d4af37)
![Responsivo](https://img.shields.io/badge/mobile%20%2B%20desktop-responsivo-0a0a0a?style=for-the-badge&labelColor=0a0a0a&color=d4af37)

**Site institucional da Founder's, agência de sites, sistemas, automações e atendimento para empresas.**
<br>
Feito em São Paulo · desde 2024 · +250 projetos entregues

<br>

[Sobre](#sobre) · [Pré-visualização](#pré-visualização) · [Destaques](#destaques) · [Estrutura](#estrutura) · [Como rodar](#como-rodar) · [Publicação](#publicação) · [Identidade visual](#identidade-visual) · [Contato](#contato)

<img src="docs/brand/divider.svg" alt="" width="100%">

</div>

## Sobre

A **Founder's** é uma prestadora de serviços tecnológicos para empresas, com foco em escalabilidade e resultados. Une **sites**, **sistemas internos**, **automações** e **atendimento** sob medida para tirar o peso operacional do time da empresa e transformar processos em crescimento.

Este repositório é o **site institucional** da agência: uma página única, rápida e sem dependências, que apresenta os serviços, os projetos entregues e leva o visitante até um briefing direto com a equipe.

<div align="center">
<img src="docs/screenshots/hero.jpg" alt="Hero do site da Founder's em tela cheia, com o título e o botão Quero escalar" width="100%">
</div>

## Pré-visualização

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/escale.jpg" alt="Seção Escale o seu negócio, com Sites, Sistemas, Automações e Atendimento"><br><sub><b>Escale o seu negócio</b> · os quatro serviços em uma lista editorial</sub></td>
    <td width="50%"><img src="docs/screenshots/quem-somos.jpg" alt="Seção Conheça a Founder's, com o número +250 em dourado"><br><sub><b>Conheça a Founder's</b> · o +250 se enche de dourado conforme a rolagem</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/projetos.jpg" alt="Seção Projetos com cartões em leque"><br><sub><b>Projetos</b> · cartões em leque, o clicado vem para a frente</sub></td>
    <td width="50%"><img src="docs/screenshots/motivo.jpg" alt="Seção Quanto custa o potencial da sua empresa, com carrossel de casos"><br><sub><b>Quanto custa o potencial da sua empresa?</b> · carrossel de casos reais</sub></td>
  </tr>
</table>

### No celular

<div align="center">
<img src="docs/screenshots/mobile-hero.jpg" alt="Hero no celular, ocupando a tela inteira" width="260">
&nbsp;&nbsp;
<img src="docs/screenshots/mobile-escale.jpg" alt="Seção Escale o seu negócio no celular" width="260">
&nbsp;&nbsp;
<img src="docs/screenshots/mobile-necessidade.jpg" alt="Seção O que te falta para o sucesso no celular" width="260">
</div>

## Destaques

| | |
|---|---|
| **Hero em tela cheia** | Ocupa 100% da altura no computador e no celular, com fundo técnico em grade e título de grande escala. |
| **Dourado em movimento** | Botões e palavras em destaque têm um degradê dourado que desliza devagar dentro do elemento. |
| **Briefing em etapas** | Janela de contato em passos, com máscara de telefone, sugestão de e-mail e ajuste automático acima do teclado do celular. |
| **Seleção do que falta** | Chips que o visitante marca e que já seguem preenchidos no briefing. |
| **Cursor próprio** | No computador, cursor com movimento "pesado" (inércia) e quatro estados: seta, mão, texto e bloqueado. |
| **Sons discretos** | Efeitos sonoros sintetizados no navegador (sem arquivos de áudio) nos botões de chamada e na janela de briefing, só ao clicar e com volume baixo. Há um interruptor "Sons" no rodapé. |
| **Animações discretas** | Entradas de 0,4 a 0,6 s, com intervalo curto entre itens. Quem ativa "reduzir movimento" no sistema vê tudo parado. |
| **Mobile de verdade** | Layout pensado para o celular, sem rolagem horizontal, com barra de navegação inferior. |
| **Credibilidade** | Rodapé com contato e localização, aviso de privacidade, ícone da aba, título e descrição para buscadores, dados estruturados e link para pular ao conteúdo. |
| **Privacidade** | Sem cookies de rastreamento, sem anúncios e sem fontes ou scripts de terceiros: o briefing só sai do navegador quando o visitante envia pelo WhatsApp. |
| **Sem dependências** | HTML, CSS e JavaScript puros, num único arquivo. Sem build, sem framework, sem pacotes. |

## Estrutura

```text
.
├── index.html            # o site inteiro: marcação, estilos e scripts
├── 404.html              # página de erro no mesmo estilo
├── robots.txt
├── assets/
│   ├── fonts/            # fontes locais (nenhum pedido a servidores de terceiros)
│   ├── icons/            # ícone da aba e do celular
│   ├── img/              # fotos, pôsteres dos projetos e imagens das seções
│   ├── video/            # vídeos dos cartões de projeto
│   └── cursor/           # imagens do cursor (seta, mão, texto, bloqueado)
├── docs/
│   ├── brand/            # banner e divisor deste README
│   └── screenshots/      # capturas de tela usadas aqui
├── LICENSE
└── README.md
```

## Como rodar

Não há nada para instalar. Basta servir a pasta com qualquer servidor estático.

```bash
# clonar
git clone https://github.com/raulbarbosamachado2009-beep/Founder-s-.git
cd Founder-s-

# opção 1: Python
python3 -m http.server 8080

# opção 2: Node
npx serve .
```

Depois, abra **http://localhost:8080**.

> Abrir o `index.html` direto no navegador também funciona, mas alguns recursos (como os vídeos dos cartões) carregam melhor por um servidor local.

## Publicação

Como é um site estático, qualquer hospedagem serve. No **GitHub Pages**:

1. Abra **Settings → Pages** neste repositório.
2. Em **Build and deployment**, escolha **Deploy from a branch**.
3. Selecione o branch `main` e a pasta `/ (root)`, e salve.
4. Em alguns minutos o site fica no ar em `https://raulbarbosamachado2009-beep.github.io/Founder-s-/`.

## Identidade visual

Preto e grafite como base, branco para o texto e **dourado** como único destaque, usado em ações, números e na palavra-chave do título.

| Cor | Uso | Código |
|---|---|---|
| ![](https://img.shields.io/badge/%20%20%20%20%20-050505?style=flat-square) | Fundo escuro | `#050505` |
| ![](https://img.shields.io/badge/%20%20%20%20%20-ffffff?style=flat-square) | Texto principal | `#FFFFFF` |
| ![](https://img.shields.io/badge/%20%20%20%20%20-f6e7a8?style=flat-square) | Dourado claro (brilho) | `#F6E7A8` |
| ![](https://img.shields.io/badge/%20%20%20%20%20-d4af37?style=flat-square) | Dourado base | `#D4AF37` |
| ![](https://img.shields.io/badge/%20%20%20%20%20-b8902b?style=flat-square) | Dourado escuro (sombra) | `#B8902B` |
| ![](https://img.shields.io/badge/%20%20%20%20%20-fbf9f4?style=flat-square) | Fundo claro das seções | `#FBF9F4` |

**Tipografia:** família sem serifa de traço fino (estilo SF Pro) para títulos e textos, e itálico com serifa para a palavra em destaque do título principal.

## Contato

<div align="center">

**Founder's** · São Paulo, SP

[![WhatsApp](https://img.shields.io/badge/WhatsApp-(11)%2091962--5981-0a0a0a?style=for-the-badge&logo=whatsapp&logoColor=d4af37)](https://wa.me/5511919625981)

Quer escalar o seu negócio? Fale com a gente.

<img src="docs/brand/divider.svg" alt="" width="100%">

<sub>© 2024–2026 Founder's. Todos os direitos reservados. Veja o arquivo <a href="LICENSE">LICENSE</a>.</sub>

</div>
