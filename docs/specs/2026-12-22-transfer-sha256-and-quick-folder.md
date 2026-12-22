# C2 — feat(transfer): exibir confirmação SHA-256 opcional para APKs/EXEs recebidos e atalhos de pasta destino

> Rascunho de especificação. Esta PR altera apenas documentação. Implementação, build de aplicativo, validação em dispositivo e publicação não foram executados.

## Contexto / Oportunidade
Como você gera muitos APKs e EXEs release versionados diariamente para transferir entre PC e Android, ter um check rápido de SHA-256 ao receber um binário no localsend (e pasta favorita por extensão .apk/.exe) evita instalar arquivo corrompido ou antigo.
## Fora de Escopo (Non-goals)
Não alterar o protocolo HTTP/mDNS do LocalSend (manter 100% compatível com clientes oficiais v1.19.x).
## Critérios de Aceite
Testes unitários para hash SHA-256 em streaming (baixo consumo de RAM) e seleção de pasta por extensão.

Entrega versionada: gerar APK/EXE release versionado se houver mudança no app.

## Limites adicionais

Não converter um hash calculado localmente em prova de origem. Não mudar HTTP/mDNS ou introduzir troca de hashes no protocolo. Não gravar fora de pasta autorizada.

## Validação da implementação futura

Após recebimento completo de APK/EXE, calcular SHA-256 por streaming quando solicitado. Mostrar «calculado» sem referência; mostrar «confere» ou «não confere» apenas se comparado a um hash esperado fornecido separadamente. Preset por extensão deve ter fallback para a pasta padrão.

Registrar comandos, versões e PASS / FAIL / NOT RUN. Publicar artefato versionado e changelog somente quando o escopo funcional e os testes aplicáveis estiverem concluídos, pelo processo de release do projeto.
