<img src="assets/cover.jpg" alt="GETA CLIPS" width="100%">

# GETA CLIPS

Plataforma SaaS que transforma vídeos longos e transmissões ao vivo em cortes verticais prontos para TikTok, Shorts e Reels, com legendas automáticas, nota de potencial para cada corte e sugestões de título, descrição e hashtags.

> Repositório de apresentação. O código-fonte é privado.

## Problema

Quem faz lives ou vídeos longos gasta horas assistindo ao material para achar os melhores momentos, recortar em formato vertical e legendar. O GETA CLIPS automatiza essa etapa: o usuário cola um link ou envia um arquivo e recebe os cortes prontos para publicar.

## Funcionalidades

- Entrada por link do YouTube, Twitch, Kick e TikTok, ou por upload de arquivo.
- Acompanhamento de lives em andamento, com análise por segmento.
- Transcrição automática e legendas palavra por palavra, com animação conforme o plano.
- Seleção dos melhores trechos por IA, com nota de potencial de 0 a 10.
- Sugestões de título, descrição e hashtags para cada corte.
- Formatos 9:16, 1:1 e 16:9, exportação em até 1080p.
- Editor de clipes no navegador.
- Publicação direta no YouTube a partir da conta conectada.
- Contas com e-mail e senha ou login com Google.
- Planos Free, Starter e Pro com sistema de créditos, fila de processamento com prioridade por plano e prazos de retenção.
- Pagamento por cartão (assinatura), Pix e boleto via Stripe.

## Arquitetura

```
Navegador (HTML + módulos JS, sem build)
        │
        ▼
API FastAPI ── contas, planos, créditos, pagamentos, publicação
        │
        ├── Processamento local: download, transcrição, cortes, renderização
        └── Worker GPU serverless (CUDA): transcrição e renderização pesadas
                │
                └── Armazenamento de objetos compatível com S3
```

Decisões de engenharia:

- **Créditos em livro-razão** com chave de idempotência e cobrança transacional, para evitar cobrança dupla e permitir reembolso automático quando um trabalho falha.
- **Download sob demanda:** para links, baixa primeiro só o áudio, escolhe os cortes e depois baixa apenas os trechos necessários.
- **Regras de plano decididas no servidor**, a partir de um único arquivo de configuração.
- **Plano alterado só após webhook assinado** do gateway de pagamento, com processamento idempotente por evento.
- **Segurança:** senhas com Argon2, cookie HttpOnly com proteção CSRF, CSP sem script inline, bloqueio de SSRF, mídia servida apenas ao dono e tokens de redes sociais criptografados.

## Tecnologias

| Área | Tecnologias |
|---|---|
| Linguagens | Python, JavaScript, HTML, CSS |
| Backend | FastAPI, Uvicorn |
| Banco de dados | SQLite |
| Vídeo e áudio | FFmpeg, yt-dlp, faster-whisper |
| IA | Anthropic Claude API |
| GPU | RunPod Serverless, NVIDIA CUDA, Docker |
| Pagamentos | Stripe (cartão, Pix, boleto) |
| Integrações | Google OAuth, YouTube Data API v3 |
| Armazenamento | S3 compatível (boto3) |
| Testes | pytest, testes end-to-end no navegador |

## Status

Em produção em [getaclips.com.br](https://getaclips.com.br). Publicação no TikTok em sandbox, aguardando aprovação da plataforma.

## Telas

Capturas de uma instalação de demonstração, com conta e vídeo de teste.

<img src="assets/landing.png" alt="Página inicial" width="100%">

<img src="assets/recursos.png" alt="Recursos" width="100%">

| Criar clipes | Projeto com clipe gerado |
|---|---|
| <img src="assets/criar-clipes.png" alt="Criar clipes"> | <img src="assets/projeto.png" alt="Projeto"> |

<img src="assets/editor.png" alt="Editor de legendas" width="100%">

| Página inicial no celular | Dashboard no celular |
|---|---|
| <img src="assets/landing-mobile.png" alt="Landing mobile" width="280"> | <img src="assets/dashboard-mobile.png" alt="Dashboard mobile" width="280"> |

## Minha participação

Desenvolvimento completo do projeto: programação do backend, frontend, integrações e implantação.

## Créditos

- **Matheus**: desenvolvimento e programação
- **Thalles**: sócio
