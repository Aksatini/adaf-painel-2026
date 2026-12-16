# ADAF — Painel de Gestão 2026

Painel estático responsivo para acompanhar os indicadores das quatro bases de 2026 fornecidas pela ADAF. Não depende de banco de dados, API, servidor de aplicação ou instalação de pacotes.

## Arquivos

- `index.html`: página principal, navegação e estrutura.
- `style.css`: estilos, layout responsivo, animações e impressão.
- `app.js`: filtros, gráficos, comparação de metas, tabelas e exportação CSV.
- `data.js`: dados consolidados das fontes de 2026.

## Executar

Abra o arquivo `index.html` no navegador. Mantenha todos os arquivos na mesma pasta.

## Publicar em um repositório Git

1. Extraia o ZIP.
2. Crie um repositório no GitHub.
3. Envie os arquivos extraídos à raiz do repositório (não envie apenas o ZIP).
4. Se a publicação pública for autorizada, configure a hospedagem estática para servir a raiz do repositório onde está o `index.html`.

Exemplo de envio via terminal, dentro da pasta extraída:

```bash
git init
git add .
git commit -m "Painel de gestão ADAF 2026"
git branch -M main
git remote add origin URL_DO_REPOSITORIO
git push -u origin main
```

## Proteção dos dados

O arquivo `data.js` contém os registros reais, inclusive informações administrativas das planilhas. Use repositório privado e hospedagem com controle de acesso, salvo autorização expressa para divulgação. Um site estático público expõe os dados do JavaScript a qualquer visitante. Não há autenticação implementada neste projeto; repositório privado não garante que a página hospedada também seja privada.

## Atualização

A base é estática e deve ser atualizada em `data.js` mediante revisão das planilhas de referência. Os dados não são sincronizados automaticamente com o SICPLAN. Preserve os períodos de referência, unidades e distinção entre zero e ausência de lançamento.
