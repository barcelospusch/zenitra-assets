# Manutenção

## Capacidade

| Indicador | Limite interno | Ação |
| --- | --- | --- |
| Cota por estabelecimento | 50 MB | Conferir principais e miniaturas antes de cada envio. |
| Alerta de crescimento | 500 MB | Investigar tendência, órfãos e frequência de substituições. |
| Revisão obrigatória de infraestrutura | 1 GB | Avaliar capacidade e planejar a [migração](migration.md). |

São critérios internos da Zenitra, sem relação com limites oficiais garantidos pelo GitHub. Acompanhe tanto o conteúdo atual quanto o histórico.

Em um clone completo atualizado, na raiz, use PowerShell:

```powershell
git rev-parse HEAD
git ls-tree -r -l HEAD | ForEach-Object {
    if ($_ -match '^\\d+ blob \\S+\\s+(\\d+)\\t') { [long]$Matches[1] }
} | Measure-Object -Sum
git count-objects -vH
```

Registre data, commit, soma em bytes da árvore atual e os campos `size` e `size-pack` dos objetos Git locais. Compare medições do mesmo clone ao longo do tempo. O armazenamento de objetos inclui versões atuais e anteriores e varia com a compactação. Não some essas medidas à árvore atual nem as trate como medição exata do servidor.

## Reconciliação com o Firestore

1. Fixe o commit auditado e liste os caminhos com `git ls-tree -r --name-only HEAD -- tenants/`. Ignore `tenants/.gitkeep`.
2. Compare com os pares esperados no Firestore. Separe arquivos ausentes, pares incompletos, divergências de tamanho, SHA ou checksum e arquivos sem registro ou referência.
3. Some os bytes por tenant, incluindo miniaturas e pendências. Investigue diferenças com a cota contabilizada e revise a capacidade disponível.
4. Antes de classificar um órfão, confira uploads em andamento, snapshots, rascunhos e referências atuais. Revalide a branch e o Firestore após a análise. Encaminhe a lista para revisão humana, sem exclusão automática.

## Saúde da integração

Acompanhe falhas por operação, latência e cota restante da API. Para 401 ou 403, confira validade, permissões e limites. Para 404, confira acesso, branch e caminho. Para 409 ou 422, revise SHA, concorrência e corpo da requisição. Em limitação de taxa, respeite o prazo de espera informado. Em falhas transitórias, limite as tentativas e confira o estado antes de repetir escritas. Nunca registre cabeçalhos de autenticação.

Revise periodicamente a expiração e siga o [procedimento de rotação](security.md).

## Backup e restauração

Mantenha em local protegido e separado um espelho Git com todas as referências e um backup correspondente do Firestore pelo Platform. Registre o commit e o instante de corte. Restrinja o acesso e defina retenção com os responsáveis. Teste a restauração em ambiente isolado, conferindo pares, referências e checksums antes de qualquer republicação.
