# Zenitra Assets

> **Armazenamento público provisório para desenvolvimento e validação inicial.** Esta solução não oferece infraestrutura comercial definitiva. Qualquer pessoa poderá acessar as imagens desde o envio, mesmo com o cardápio em rascunho.

O Zenitra Assets guarda logotipos, capas, fotos de produtos, imagens de categorias, miniaturas e outros recursos gráficos autorizados para o Zenitra Menu e o Zenitra Platform.

O Platform valida e processa as imagens, grava os arquivos pela API REST do GitHub e mantém os metadados no Firestore. Este repositório não exige instalação, servidor ou deploy.

## Organização

```text
tenants/{tenantId}/
├── branding/
├── products/{productId}/
└── categories/{categoryId}/
docs/                     Guias técnicos
.github/CODEOWNERS.example
```

O Platform cria cada caminho no primeiro envio. Cada pasta de mídia recebe pares de arquivos `{assetId}.webp` e `{assetId}-thumb.webp`. Ao trocar uma imagem, gere outro identificador. A cota inicial de 50 MB por estabelecimento inclui as miniaturas. Consulte as [convenções de armazenamento](docs/storage-conventions.md).

## Antes do primeiro envio

1. Confirme que a estrutura está publicada em `main` e que o acesso público foi autorizado. Revise o histórico antes de tornar o repositório público.
2. Configure o token restrito e as variáveis somente no servidor do Platform seguindo o [guia de integração](docs/integration.md).
3. Confira se o Platform informa o caráter público do envio e verifica a autorização de divulgação. Nunca envie dados privados, originais ou segredos. Consulte as [regras de segurança e privacidade](docs/security.md).

## Operação e limites

A [arquitetura](docs/architecture.md) separa a identidade dos arquivos das URLs de entrega. O domínio `raw.githubusercontent.com` não oferece garantias equivalentes às de uma CDN comercial contratada. Exclusões podem deixar cópias no histórico e em caches.

Siga o [guia de manutenção](docs/maintenance.md) para reconciliar arquivos, revisar cotas e acompanhar o histórico. Aos 500 MB, investigue o crescimento. A 1 GB, a revisão de infraestrutura é obrigatória. O [plano de migração](docs/migration.md) descreve como trocar de provedor preservando IDs e referências.
