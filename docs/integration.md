# Integração com o Zenitra Platform

## Preparação manual no GitHub

Publique a estrutura inicial na branch `main`. Confirme o proprietário, a visibilidade pública autorizada e se as regras da branch permitem os commits do responsável pela integração. Se exigirem revisão, alinhe o fluxo de publicação antes de habilitar uploads. O modelo `.github/CODEOWNERS.example` é opcional e fica inativo até ser preenchido e renomeado para `CODEOWNERS`.

### Fine-grained Personal Access Token

1. Abra as configurações da conta GitHub em **Settings**.
2. Entre em **Developer settings** → **Personal access tokens** → **Fine-grained tokens**.
3. Selecione **Generate new token**, dê um nome ao token e defina uma expiração compatível com a rotina de rotação.
4. Em **Resource owner**, escolha o proprietário do repositório. Em **Only select repositories**, selecione exclusivamente `zenitra-assets`.
5. Em **Repository permissions**, conceda **Contents → Read and write**. Não adicione permissões administrativas ou acesso a outros repositórios.
6. Gere o token e armazene-o diretamente nos segredos do servidor do Platform. Se a organização exigir aprovação, aguarde a liberação antes de testar.

## Ambiente exclusivo do Platform

```env
STORAGE_PROVIDER=github
GITHUB_ASSETS_OWNER=
GITHUB_ASSETS_REPOSITORY=zenitra-assets
GITHUB_ASSETS_BRANCH=main
GITHUB_ASSETS_TOKEN=
```

Preencha o proprietário com o login da conta ou organização. Injete o token somente no servidor. Não crie um arquivo de ambiente neste repositório. Consulte os procedimentos de [rotação e revogação](security.md).

## API REST do GitHub

Use a base `https://api.github.com` e envie `Authorization: Bearer {token}` e `Accept: application/vnd.github+json` no servidor. Substitua owner, repo e branch pelos valores configurados. Construa o caminho conforme as [convenções](storage-conventions.md).

| Operação | Endpoint | Uso |
| --- | --- | --- |
| Consultar | `GET /repos/{owner}/{repo}/contents/{path}` | Passe a branch em `ref` e confira o SHA do blob. |
| Criar | `PUT /repos/{owner}/{repo}/contents/{path}` | Envie `branch`, `message` e `content` em Base64, sem SHA de substituição. |
| Remover | `DELETE /repos/{owner}/{repo}/contents/{path}` | Após verificar referências, envie `branch`, `message` e o `sha` atual do arquivo. |

Teste primeiro a leitura de `tenants/.gitkeep` em `main`. No primeiro envio autorizado, confira os dois arquivos, seus checksums, a leitura pública sem token e o registro no Firestore. Serialize escritas na mesma branch. Em caso de resposta perdida, confira o caminho e o checksum antes de repetir. Interrompa em caso de conteúdo divergente.

Para um único commit com as duas versões, use a Git Data API. Leia a ponta da branch e a árvore do commit, crie os dois blobs e monte uma árvore com a anterior em `base_tree`. Crie o commit com a ponta lida como pai e avance a referência sem forçar. Se a ponta mudar, releia e revalide os caminhos antes de tentar novamente.

## Entrega pública

Para o repositório público na branch padrão configurada acima, o `StorageProvider` resolve a URL pelo caminho:

```text
https://raw.githubusercontent.com/{owner}/zenitra-assets/main/{path}
https://raw.githubusercontent.com/OWNER/zenitra-assets/main/tenants/TENANT_ID/products/PRODUCT_ID/ASSET_ID.webp
```

Use o ID como chave e trate a URL como dado derivado. Não dependa de URLs temporárias de endpoints autenticados. O serviço raw não oferece garantias equivalentes às de uma CDN comercial contratada. Nenhuma CDN externa é obrigatória.
