# Minha Figurinha Copa 2026

Projeto pronto para deploy na Vercel.

## Estrutura

- `index.html`: funil completo em arquivo unico.
- `api/figurinha.js`: function serverless que chama a OpenAI sem expor a chave no navegador.
- `vercel.json`: configuracao da Vercel.

## Variaveis na Vercel

Configure em Project Settings > Environment Variables:

- `OPENAI_API_KEY`: sua chave da OpenAI.
- `OPENAI_MODEL`: opcional. Padrao: `gpt-5`.

## Deploy

Via painel da Vercel:

1. Importe este diretorio como projeto.
2. Configure `OPENAI_API_KEY`.
3. Deploy.

Via CLI:

```bash
vercel --prod
```

O HTML ja usa `/api/figurinha` como proxy padrao.
