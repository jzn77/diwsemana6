# Guider — Home-page Responsiva com Bootstrap (v2.0)

Guia digital de cidades brasileiras. Esta é a refatoração da home-page do projeto **Guider**, originalmente construída em HTML5 + CSS3 puros (v1.0) e agora migrada para o framework **Bootstrap 5** (v2.0).

---

## Descrição do projeto

O **Guider** é um site que apresenta destinos turísticos do Brasil — Belo Horizonte, Rio de Janeiro e Ouro Preto. A home-page traz um banner principal, uma seção institucional sobre o projeto, uma vitrine de destinos em cards e um rodapé com contato e redes sociais.

A versão **v2.0** mantém todo o conteúdo e a identidade visual da v1.0, mas substitui a responsividade manual (Flexbox + Grid + Media Queries) pelo sistema de grid e pelos componentes prontos do Bootstrap, resultando em um código mais enxuto e padronizado.

---

## Tecnologias utilizadas

- **HTML5** — marcação semântica (`header`, `nav`, `main`, `section`, `article`, `footer`).
- **CSS3** — apenas ajustes estéticos (cores, hover, gradientes); sem media queries.
- **Bootstrap 5.3.3** (via CDN) — grid responsivo, navbar, cards e classes utilitárias.
- **Bootstrap Icons 1.11.3** (via CDN) — ícones vetoriais.
- **Git / GitHub** — versionamento por etapas com tags.

---

## Estrutura de arquivos

```
projeto/
├── index.html             # Home-page refatorada com Bootstrap
├── css/
│   └── styles.css         # Estilos personalizados (sem media queries)
├── img/
│   ├── bh.jpg
│   ├── rio.jpg
│   └── ouropreto.jpg
└── README.md              # Este arquivo
```

---

## Explicação da responsividade

A responsividade é feita **integralmente pelo Bootstrap**, sem nenhuma media query personalizada para layout. As principais técnicas utilizadas:

**Grid System** — todas as seções usam a tríade `container > row > col-*`. As colunas usam breakpoints como `col-md-6` (2 colunas a partir de 768px) e `col-lg-4` (3 colunas a partir de 992px), reorganizando-se automaticamente para 1 coluna no mobile.

**Componente Navbar** — `navbar-expand-lg` faz o menu virar um botão hamburger (`navbar-toggler`) abaixo de 992px, com colapso/expansão controlado pelo Bootstrap JS.

**Componente Cards** — usa `card`, `card-img-top`, `card-body` e `h-100` (todos os cards com a mesma altura).

**Classes utilitárias** — espaçamento (`py-5`, `g-4`, `mb-3`), tipografia (`display-5`, `lead`, `fw-bold`), cores (`text-primary`, `bg-light`, `text-white-50`), shadow (`shadow-sm`, `shadow`) e display (`d-flex`, `flex-column`, `text-lg-start`).

**Comportamento por breakpoint:**

| Largura          | Layout                                                     |
|------------------|------------------------------------------------------------|
| `< 576px`  (xs)  | Tudo em 1 coluna; menu colapsado.                          |
| `≥ 576px`  (sm)  | Destaques internos do "Sobre" em 2 colunas.                |
| `≥ 768px`  (md)  | Banner e "Sobre" em 2 colunas; cards em 2 colunas; footer em 3 colunas. |
| `≥ 992px`  (lg)  | Cards em 3 colunas; navbar expandida horizontalmente.      |

Resultado: layout em **2 colunas no desktop** e **1 coluna no mobile**, resolvido 100% pelo grid do Bootstrap.

---

## Implementação Bootstrap — resumo

| Item da v1.0 (CSS puro)            | Substituído por (Bootstrap)                      |
|------------------------------------|--------------------------------------------------|
| `.header-container` em flexbox     | `.navbar.navbar-expand-lg` + `.container`        |
| `<ul>` de menu com flex            | `.navbar-nav` com `.nav-item` + `.nav-link`      |
| `.banner` com `display: grid`      | `.row` + `.col-lg-6`                             |
| `.sobre` com `display: grid`       | `.row` + `.col-md-6` (e `.col-sm-6` interno)     |
| `.grid-cards` com `auto-fit`       | `.row` + `.col-12 col-md-6 col-lg-4`             |
| `.card` customizado                | Componente `.card` + `.card-img-top` + `.card-body` |
| `.footer-container` com flex       | `.row` + `.col-md-4`                             |
| Media queries `@media (max-width)` | **Removidas** — breakpoints já no grid           |

---

## Instruções de execução

1. Clone o repositório:
   ```bash
   git clone <url-do-repositorio>
   cd projeto
   ```

2. Abra `index.html` em qualquer navegador moderno:
   - Duplo clique no arquivo, **ou**
   - Use a extensão *Live Server* no VS Code para hot reload.

> Como o Bootstrap é carregado via CDN, é necessário estar **conectado à internet** para que a página carregue corretamente.

---

## Etapas com Git

```bash
# 📌 Etapa 1 — Estrutura inicial
git add index.html img/
git commit -m "Criação da estrutura HTML inicial da home-page"

# 📌 Etapa 2 — Responsividade com Bootstrap
git add index.html css/styles.css
git commit -m "Implementação da responsividade com Bootstrap"
git tag -a v2.0 -m "Responsividade Bootstrap"

# 📌 Etapa 3 — Finalização e documentação
git add README.md
git commit -m "Finalização do projeto e documentação no README"

# 📦 Entrega final
git push origin main --tags
```

---

## Prints

### Versão desktop

```
+----------------------------------------------------------------------+
| 🌍 Guider     Início   Sobre   Destinos   Contato                    |
+----------------------------------------------------------------------+
|                                                                      |
|   Descubra lugares incríveis    |     [   imagem do Rio   ]          |
|   pelo Brasil                   |                                    |
|   ───────────────────           |                                    |
|   O Guider é o seu guia ...     |                                    |
|   [ Ver destinos ]              |                                    |
|                                                                      |
+----------------------------------------------------------------------+
|   Sobre o Guider                |    📍 Destinos    🍴 Experiências   |
|   Texto institucional...        |    📱 Responsivo  💚 Comunidade     |
+----------------------------------------------------------------------+
|              Destinos em destaque                                    |
|   [ Belo Horizonte ]   [ Rio de Janeiro ]   [ Ouro Preto ]           |
+----------------------------------------------------------------------+
|  🌍 Guider     |   📞 Contato        |   📷 Redes sociais            |
+----------------------------------------------------------------------+
```

### Versão mobile

```
+----------------------------+
| 🌍 Guider              [≡] |
+----------------------------+
|   [ imagem do Rio ]        |
|                            |
|   Descubra lugares         |
|   incríveis pelo Brasil    |
|   ────────────────         |
|   O Guider é o seu...      |
|   [ Ver destinos ]         |
+----------------------------+
|   Sobre o Guider           |
|   Texto institucional...   |
|                            |
|   📍 Destinos selecionados  |
|   🍴 Experiências locais    |
|   📱 100% responsivo        |
|   💚 Feito por quem viaja   |
+----------------------------+
|   Destinos em destaque     |
|   [ Belo Horizonte ]       |
|   [ Rio de Janeiro ]       |
|   [ Ouro Preto ]           |
+----------------------------+
|   🌍 Guider                 |
|   📞 Contato                |
|   📷 Redes sociais          |
+----------------------------+
```

> *Substitua os blocos acima por capturas reais (`img/print-desktop.png` e `img/print-mobile.png`) quando disponíveis.*

---

## Histórico de versões

| Versão | Tag    | Descrição                                       |
|--------|--------|-------------------------------------------------|
| v1.0   | `v1.0` | Home-page com HTML + CSS puro (Flex/Grid/MQ).   |
| v2.0   | `v2.0` | Refatoração responsiva com Bootstrap 5.         |

---

## Autor

João — Projeto acadêmico Web (2026).
