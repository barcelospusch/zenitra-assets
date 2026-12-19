# Arquitetura

Cada tenant corresponde a um estabelecimento cadastrado no Zenitra Platform. A pasta separa os arquivos por estabelecimento, mas não restringe a leitura pública.

## Da seleção à publicação

1. O Platform confirma a autorização de publicação e o vínculo do operador com o tenant e o recurso de destino.
2. O servidor processa as duas versões conforme as [convenções](storage-conventions.md), reserva espaço na cota e registra o envio pendente no Firestore.
3. O adaptador GitHub de `StorageProvider` grava os binários via API REST. A partir desse ponto os arquivos já podem ser públicos.
4. O Platform confere as duas versões, registra os resultados e ativa a referência no Firestore. Os snapshots públicos do Menu passam a usar as URLs resolvidas pelo provedor.
5. Se o envio falhar, mantenha a referência anterior e reconcilie o par pendente antes de repetir a operação.

## Fonte de dados

O Firestore do Platform é a única fonte de metadados. Registre `assetId`, `tenantId`, provedor, data de criação, referências e status. Para cada versão, registre caminho, URL pública, tamanho em bytes, dimensões, checksum e SHA do blob do GitHub. Use o checksum dos bytes para conferir integridade entre provedores e o SHA do blob para operações no GitHub.

Vincule os recursos pelo ID do asset. A URL pode mudar durante uma migração. Não grave cadastros, manifestos JSON de clientes ou produtos nem dados comerciais aqui.

## Operação

O Git armazena os WebP diretamente, sem Git LFS. Não há processamento por GitHub Actions, workflows por upload ou commits recursivos. Uma eventual auditoria manual deve apenas relatar divergências, sem remover arquivos.
