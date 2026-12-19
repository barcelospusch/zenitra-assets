# Convenções de armazenamento

## Caminhos autorizados

| Uso | Diretório |
| --- | --- |
| Logotipo, capa e identidade visual | `tenants/{tenantId}/branding/` |
| Foto de produto | `tenants/{tenantId}/products/{productId}/` |
| Imagem de categoria | `tenants/{tenantId}/categories/{categoryId}/` |

Cada diretório recebe a imagem principal `{assetId}.webp` e a miniatura `{assetId}-thumb.webp`. Exemplo apenas ilustrativo de um par:

```text
tenants/tnt_01/products/prd_01/ast_01.webp
tenants/tnt_01/products/prd_01/ast_01-thumb.webp
```

Use apenas IDs únicos, imutáveis, gerados e autorizados pela aplicação. Monte o caminho no servidor com segmentos validados. Rejeite caminhos relativos fornecidos pelo usuário, separadores nos IDs, espaços, acentos e caracteres especiais desnecessários. Nunca use nomes pessoais, nomes de estabelecimentos, e-mails, CPF, CNPJ ou o nome original do arquivo.

Toda substituição recebe um novo `assetId`. Não sobrescreva nem reutilize caminhos. Só avalie a remoção do par anterior após atualizar e verificar as referências.

## Processamento no Platform

| Parâmetro | Valor inicial |
| --- | --- |
| Formato final | WebP |
| Maior lado da principal | Até 1200 px |
| Maior lado da miniatura | 400 px |
| Qualidade inicial | 75% |
| Meta por principal | 50–150 KB |
| Cota por tenant | 50 MB |

Valide o conteúdo real, aplique a orientação e remova o EXIF antes de gravar as duas versões, preservando a proporção. A faixa em KB é uma meta de otimização. Some os bytes das duas versões ao consumo do tenant e considere envios simultâneos antes de autorizar a gravação.

Nunca armazene originais, SVG enviados por usuários, executáveis, scripts, documentos, arquivos compactados ou mídia fora do formato autorizado.

## Mensagens de commit

```text
assets: upload {assetId}
assets: remove {assetId}
assets: cleanup orphaned files
docs: update storage documentation
chore: initialize assets repository
```

Agrupe principal e miniatura no mesmo commit quando possível. Não inclua nomes de clientes, e-mails ou dados pessoais nas mensagens. Deixe os commits de mídia a cargo do Platform.
