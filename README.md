# Apex Industrial • Regional Sul — Painel Comercial, Estoque, S&OP & Market Share 2027

Versão de portfólio **100% fictícia e anonimizada** de um painel executivo de RevOps / Gestão Comercial / Estoque / S&OP / Market Share por Área de Atuação.

> **Aviso de privacidade:** Todos os dados, marcas, filiais (`BR-01 Matriz`, `BR-02 Norte`, `BR-03 Serra`), vendedores, metas, pedidos e números de mercado exibidos neste projeto são inteiramente fictícios, criados exclusivamente para fins de demonstração e portfólio. Não há nenhuma referência a empresas ou bases reais.

## Estrutura do repositório

- `index.html` — Aplicação SPA estática completa (Chart.js 4.4.3 embutido + dados demo em `getDemoSnapshot()`).
- `assets/tailwindcss.min.js` — Bundle local do Tailwind CSS para carregamento rápido e sem dependências de URLs de desenvolvimento.
- `.nojekyll` — Garante publicação direta de arquivos estáticos no GitHub Pages.
- `.gitignore` — Evita o commit de arquivos temporários, caches de deploy e planilhas CSV locais.

## Principais módulos

1. **Painel Principal** — KPIs executivos, gráficos interativos em Chart.js e card consolidado de Market Share.
2. **Metas** — Acompanhamento de faturamento realizado, projeções e desvios por filial/vendedor.
3. **Estoque** — Controle de estoque em pátio, reservas em carteira, itens a chegar e margem líquida pós-OS interna.
4. **Planejamento S&OP** — Balanço mensal de demanda, suprimentos e estoque final projetado.
5. **Lista de Preços** — Consulta e exportação de tabela comercial em HTML standalone.
6. **Market Share por Área** — Comparativo interativo de entregas próprias vs. concorrência com simulador editável em tempo real.

## Como publicar gratuitamente

### Vercel
```bash
npx --yes vercel --prod
```

### Netlify
```bash
npx --yes netlify-cli deploy --prod --dir=.
```

### GitHub Pages (via `gh`)
```bash
gh auth login && gh repo create portfolio-sop-2027 --public --source=. --remote=origin --push && gh api -X POST repos/:owner/portfolio-sop-2027/pages -f build_type=legacy -f source[branch]=main -f source[path]=/
```
