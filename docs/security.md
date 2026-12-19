# Segurança e privacidade

**Qualquer arquivo enviado poderá ser acessado por terceiros, inclusive enquanto o cardápio estiver em rascunho.** Antes do upload, o Platform deve informar essa condição e confirmar que o estabelecimento tem autorização para usar e divulgar a imagem.

Os direitos de cada imagem seguem a titularidade e as autorizações correspondentes. A publicação não concede uma licença de software livre sobre as imagens dos clientes.

## Conteúdo proibido

- Contratos, documentos administrativos ou pessoais, informações financeiras, dados de CRM e anexos de suporte.
- Dados comerciais privados, informações pessoais, fotografias privadas e imagens com divulgação pendente de autorização.
- Credenciais, tokens, senhas e chaves privadas, inclusive em exemplos, logs, mensagens de commit ou documentação.

Aplique as [validações de mídia](storage-conventions.md) no Platform. O `.gitignore` ajuda a evitar inclusões acidentais, mas não protege segredos nem impede gravações pela API.

## Rotação e revogação

Registre o responsável e a data de expiração sem copiar o segredo. Antes do vencimento, gere outro token com o [mesmo acesso mínimo](integration.md), atualize o segredo do Platform e recarregue os processos consumidores. Valide a leitura e acompanhe a próxima gravação autorizada. Em **Fine-grained tokens**, selecione o token antigo e exclua-o. Confirme que nenhum processo continua usando a credencial anterior.

Em caso de exposição, revogue imediatamente o token afetado, interrompa as operações comprometidas, revise os acessos e commits desde a possível exposição e substitua a credencial. Remover o texto exposto não invalida o segredo.

## Exclusão e retenção

Antes de excluir, confira no Firestore as referências de branding, produtos, categorias, rascunhos e snapshots publicados. Se houver uso ou dúvida, suspenda a remoção. Após autorização, remova as duas versões pelo Platform, confira a branch e atualize status e cota.

Excluir da branch atual não apaga necessariamente o histórico Git. URLs baseadas em commits podem continuar acessíveis. Caches e cópias externas podem persistir mesmo após reescrita do histórico.

Em uma publicação indevida, suspenda a divulgação no Platform, identifique caminhos e commits afetados e avalie medidas adicionais com os responsáveis e o suporte do provedor. Não há garantia de exclusão definitiva automática. Não automatize reescritas de histórico nem force push.
