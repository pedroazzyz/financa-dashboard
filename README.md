 Finanza

Painel financeiro pessoal em HTML, CSS e JavaScript puro. Sem frameworks, sem backend, sem build. É um único arquivo `index.html` — abre no navegador e já funciona.

 O que dá pra fazer

- Ver saldo, receitas, despesas e economia do mês, com variação em relação ao mês anterior
- Cadastrar, editar e excluir transações, com busca, filtros e ordenação
- Acompanhar metas financeiras com barra de progresso
- Controlar contas a pagar, com aviso de vencimento próximo ou atrasado
- Exportar e importar transações em CSV
- Alternar entre tema claro e escuro
- Usar no celular sem perder funcionalidade (layout responsivo, com menu adaptado)

Os gráficos (evolução mensal, despesas por categoria, comparativo receitas x despesas) são gerados com Chart.js e atualizam sozinhos a cada alteração.

 Como rodar

Baixe o `index.html` e abra direto no navegador. Não precisa instalar nada.

Repositório: https://github.com/pedroazzyz/financa-dashboard

Para publicar como site (GitHub Pages): Settings > Pages, branch `main`, pasta `/ (root)`. O link fica `https://pedroazzyz.github.io/financa-dashboard/`.

## Sobre os dados

Tudo fica salvo no `localStorage` do navegador. Não existe backend nem envio de dados para fora — cada pessoa que abrir o link tem seus próprios dados, isolados.

## Stack

HTML semântico, CSS puro (variáveis e grid, sem framework) e JavaScript vanilla. Chart.js via CDN para os gráficos, fontes Inter e Space Grotesk do Google Fonts.
