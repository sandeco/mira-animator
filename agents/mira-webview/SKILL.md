---
name: mira-webview
description: >-
  Coloca um site vivo dentro de um slide do Mira (novo ou existente), ocupando o
  slide inteiro (edge to edge) via iframe full-bleed. Resolve os dois problemas de
  embutir um site num deck: o iframe rouba o foco do teclado (uma guarda de
  interação deixa o site só visível até o apresentador clicar, e Esc devolve o
  controle ao deck) e sites que bloqueiam incorporação por X-Frame-Options ou CSP
  frame-ancestors (fallback com link, ou baixar o site para assets/webview/ e
  rodar offline por file protocol). Herda a Regra Zero do mira-animator. Use
  SEMPRE que o usuário disser /mira-webview, webview, embutir site, colocar um
  site no slide, site dentro do slide, iframe no slide, incorporar página, mostrar
  um site na apresentação, abrir um site no deck, ou pedir um slide que seja uma
  página web ao vivo.
---

# Skill: site vivo ocupando o slide inteiro

Insere num slide um site que ocupa o slide inteiro, de borda a borda, via iframe. Casos típicos: demo do produto ao vivo, landing page no pitch, dashboard, CodePen, mapa, documentação.

O código do slide está pronto em `references/webview-slide.html`, nesta pasta da skill. No repositório do Mira o caminho é `agents/mira-webview/references/webview-slide.html`; instalado num projeto, é `.claude/skills/mira-webview/references/webview-slide.html` (ou a pasta de skills da engine em uso). Copie de lá. Não reescreva o código de memória.

## Os dois problemas

**1. O iframe rouba o teclado.** Com o foco no site, as setas vão para o site e o apresentador fica preso no slide. A solução é a **guarda de interação**: uma camada por cima do site que o deixa visível, mas não clicável. O apresentador clica para interagir e aperta **Esc** para voltar ao deck.

Depois do clique o foco está dentro do site e o deck não ouve mais nada. Por isso o template tem a **ponte de teclado**: numa cópia local (mesma origem), Esc sai da interação, e E e P saem e voltam para o deck, mantendo os modos de edição e pintura. Num site ao vivo de outra origem o navegador não permite a ponte: com o foco dentro do site, Esc não chega ao deck. Avise o apresentador; é mais um motivo para a cópia local.

**2. Sites que bloqueiam incorporação.** Google, YouTube (home), Instagram, X, GitHub e bancos respondem com `X-Frame-Options` ou `Content-Security-Policy: frame-ancestors`, e o iframe mostra "recusou conectar". Duas regras, apuradas na prática (`dev/BUGS.md`, B2):

- O bloqueio **não é detectável em tempo de execução**. Um iframe bloqueado e um iframe de outra origem saudável dão o mesmo erro de segurança. Não tente detectar.
- O fallback **atrás** do iframe não aparece, porque a página de erro do navegador é opaca.

A decisão é tomada **na autoria**: antes de montar o slide, confira os cabeçalhos de resposta do site (um `curl -I` na URL, procurando `x-frame-options` e `frame-ancestors`). Se bloquear, marque a `<section>` com `data-blocked`; o template então sobe o fallback para cima do iframe, com o link "Abrir em nova aba".

## Duas fontes para o site

- **Ao vivo (padrão):** o iframe aponta para a URL. Depende de internet e de o site aceitar incorporação.
- **Cópia local (recomendada para apresentação crítica):** baixe a página para `assets/webview/<slug>/index.html`, de preferência num único HTML autocontido (CSS embutido, imagens como `data:`, scripts do site removidos), e aponte o iframe para ela. Nunca é bloqueada, roda por `file://` sem rede e permite a ponte de teclado. Segue a ética offline-first do Mira (ver `mira-offline`). Tudo fica em `assets/`, nada na raiz do deck.

## Regra Zero (herdada do mira-animator)

Todo slide do Mira tem loop interno, mas **nada animado passa por cima do site**. O loop vive só na guarda, enquanto ninguém clicou: a pill "Clique para navegar no site · Esc volta ao deck" pulsa, e a borda respira em laranja (#FF904D) por dentro do slide. Ao clicar, a guarda some e o site vivo passa a ser o movimento. Num slide com `data-blocked`, a borda respira no fallback.

## Composição

- A `<section>` vai com `padding: 0`, `height: 100vh` e `overflow: hidden`; o iframe preenche tudo, sem borda.
- Sem título e sem moldura por padrão: o site é o slide.
- Se o usuário pedir para mostrar a URL, ofereça uma barra de endereço fixa de cerca de 44px no topo (fundo escuro, bolinha laranja, a URL em texto) e desça o iframe na mesma medida. Avise que isso tira área do site.
- Laranja só na guarda, nunca sobre o conteúdo do site.

## Passos

1. **Destino e fonte.** Slide novo ou slide N do deck X, e a URL (ou "quero offline"). Se faltar a URL, pergunte.
2. **Checar bloqueio.** Confira os cabeçalhos do site. Se bloquear, avise o usuário e ofereça: (a) ao vivo com `data-blocked` e o fallback, ou (b) cópia local. Sem internet garantida na apresentação, recomende a cópia local.
3. **Se local:** baixe para `assets/webview/<slug>/` e aponte o iframe para o arquivo.
4. **Montar o slide:** copie `references/webview-slide.html`, troque `SLUG`, `URL` e `TITULO_DESCRITIVO`, e insira a `<section>` no deck preservando a navegação. O `<style>` e o `<script>` entram uma vez por deck: o script já atende todos os slides de webview.
5. **Conferir:** o site toma o slide inteiro; clicar entra em interação; Esc volta ao deck; na cópia local, E e P funcionam com o foco dentro do site; o fallback tem link válido.
6. **Reportar:** caminho do arquivo, fonte (ao vivo ou local), se o domínio bloqueia, e o loop interno em uma frase. Lembre o apresentador: clique para interagir, Esc para voltar ao deck.

## Checklist

- [ ] Site ocupa o slide inteiro: `padding:0`, `height:100vh`, iframe sem borda preenchendo a section.
- [ ] Guarda presente: o site só fica clicável depois do clique; Esc antes de clicar no site devolve a navegação (testado).
- [ ] Na cópia local, Esc, E e P funcionam com o foco dentro do site (testado).
- [ ] Fallback com link "Abrir em nova aba"; `data-blocked` quando o site bloqueia.
- [ ] Se o domínio bloqueia, o usuário foi avisado e a cópia local foi oferecida.
- [ ] Cópia local em `assets/webview/<slug>/`; nada na raiz do deck.
- [ ] Loop interno só na guarda (pill pulsando, borda respirando); nada animado sobre o site.
- [ ] `id` do slide único no deck (`webview-SLUG`); style e script do template uma vez só.
- [ ] Modos E e P do deck instalados (`mira/mira-edit.js`, `mira/mira-edit-free.js`, `mira/mira-draw.js`).
- [ ] Nenhum travessão; textos visíveis acentuados (segue `agents/_shared/idioma.md`).
