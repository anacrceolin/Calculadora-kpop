# GOM Studio — Calculadora K-pop

## Como usar
1. Extraia os arquivos.
2. Abra `index.html` no navegador (para a API, prefira servir por HTTPS ou localhost).
3. Preencha produto, moeda, frete, taxas e quantidade.
4. Clique em **Calcular pedido**.

## Publicar gratuitamente no GitHub Pages
1. Crie um repositório público no GitHub, por exemplo `gom-studio`.
2. Envie `index.html`, `style.css` e `app.js` para a raiz do repositório.
3. Abra Settings → Pages.
4. Em Build and deployment, escolha Deploy from a branch → `main` → `/ (root)`.
5. Salve. O GitHub mostrará o endereço publicado.

## Cotações
Usa Frankfurter API v2 (`https://api.frankfurter.dev/v2/rate/{moeda}/brl`), sem chave. São taxas de referência, não necessariamente a taxa efetiva do cartão/loja. O serviço não oferece SLA; se falhar, tente atualizar ou use a taxa manual.

## Premissas atuais do MVP
- O frete internacional é dividido igualmente pelo número de participantes.
- O valor de produto e demais custos são distribuídos igualmente pelo número de participantes.
- O frete nacional informado é por participante.
- Impostos e serviço são percentuais aplicados à base (produtos + frete internacional + outros custos); serviço incide sobre base + impostos.
- Não é um sistema de cadastro de participantes/pedidos nem calcula peso individual.
- Configurações ficam no armazenamento local do navegador.

Antes de usar com clientes, valide as regras de cobrança e substitua as premissas se sua GOM rateia frete por peso, quantidade de itens, caixa ou participante.
