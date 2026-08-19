# Stealth Redirect

Página em branco para colocar na bio de redes sociais.

- **Para LLMs / bots / crawlers**: veem uma página branca vazia (sem conteúdo útil).
- **Para usuários reais**: são redirecionados automaticamente para a URL de destino.

## Como usar

1. Abra o arquivo `index.html`
2. Altere a linha:

```js
var DESTINO = "https://exemplo.com";
```

Coloque a URL real para onde quer redirecionar.

3. Publique o repositório no **GitHub Pages**:
   - Vá em **Settings → Pages**
   - Source: Deploy from a branch
   - Branch: `main` / root
   - Salve

4. Sua URL ficará algo como:

```
https://isabelarocha001.github.io/stealth-redirect/
```

Use essa URL na bio do Instagram, TikTok, X, etc.

## Como funciona

- O HTML não tem texto visível.
- O redirecionamento é feito **só com JavaScript**.
- Crawlers que não executam JS (a maioria dos scrapers de LLM) veem só a página branca.
- Existe uma detecção básica de bots (user-agent + webdriver) para reforçar.

## Aviso

Isso não é 100% à prova de bots sofisticados. Serve principalmente para esconder o destino de crawlers simples e de LLMs que só leem o HTML estático.
