# Meu Chat (Next.js + Tailwind + API OpenAI)

## Como rodar localmente
1) Instale Node.js LTS.
2) Crie o arquivo `.env.local` na raiz copiando de `.env.example` e cole sua `OPENAI_API_KEY`.
3) No terminal:
   ```bash
   npm install
   npm run dev
   ```
4) Abra http://localhost:3000

## Deploy na Vercel (resumo)
- Suba para um repositório GitHub e importe na Vercel **ou** faça Upload do .zip.
- Em *Settings → Environment Variables*, crie `OPENAI_API_KEY`.
- Redeploy.
