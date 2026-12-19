# Migração de armazenamento

Avalie Cloudflare R2, Firebase Storage, Cloudinary ou outros serviços compatíveis com S3 conforme custos de armazenamento e entrega, disponibilidade, controle de acesso e suporte à preservação dos bytes WebP. A troca será conduzida pelo Platform via `StorageProvider`. Esta versão não executa migração automática.

## Procedimento

1. Faça [backup](maintenance.md) e inventarie os assets ativos no Firestore, que permanece como fonte principal dos metadados. Registre o commit de corte e preserve o histórico de publicação quando possível.
2. Copie principais e miniaturas para o destino sem recodificar. Preserve os IDs dos tenants e assets, as referências de produtos, categorias e branding e, quando possível, os caminhos.
3. Baixe as cópias e compare contagens, tamanhos e checksums dos bytes com os registros de origem. Reconcile alterações ocorridas desde o corte. Bloqueie a troca de lotes divergentes.
4. Guarde o mapeamento anterior em ambiente privado e atualize no Firestore o provedor, os caminhos e as URLs resolvidas para os lotes validados.
5. Regenere os snapshots públicos sem alterar as referências por ID.
6. Revalide os caches dos consumidores e verifique se apontam para o novo destino.
7. Teste a leitura pública sem credenciais no Menu e no Platform, incluindo capas, categorias, produtos e miniaturas. Acompanhe falhas e confira novos uploads.
8. Desative gradualmente o armazenamento anterior após confirmar que não há consumidores dependentes. Revogue o token quando cessar o uso e observe as [limitações de retenção](security.md).

## Reversão

Mantenha a origem disponível durante a validação. Se houver falhas, pause a troca, reconcilie novos uploads, restaure o mapeamento anterior dos lotes afetados e regenere snapshots e caches. Confira novamente a leitura antes de retomar a migração.
