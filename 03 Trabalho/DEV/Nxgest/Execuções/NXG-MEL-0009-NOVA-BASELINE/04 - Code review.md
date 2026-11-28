# Code review — nova baseline CT-011

> [!info]- Navegação
> [[00 README|Execução]] · [[03 - Implementação|Implementação]] · [[03 Trabalho/QA/Nxgest/Demandas/Melhorias/NXG-MEL-0009 Backup recuperavel e rollback do servico/09 - Nova baseline QA|Adendo QA]]

## Achados

- A política assina e verifica envelopes com chaves do teste; é deliberadamente `fixtureOnly` e não possui âncora confiável de produção. Vínculo GitHub Actions → artefato → imagem executada não foi implementado/demonstrado.
- Harness PG real preparado: verificação de contexto/imagem, limites, isolamento e limpeza por identidade/label exercitados com dublês. Interrupção abrupta ou resposta ambígua pode deixar recursos; sem limpeza ampla. Não substituir CT-N04 por dublê.
- A extração de tar é limitada a fixture privada e não demonstrada como parser operacional de arquivos de produção.
- Verificação de quiescência é dublada. Preflight e retorno preservam NO-GO; caminho positivo operacional condicional não está pronto.

## Decisão

Revisão local identificou bloqueios concretos; manter implementação em andamento, sem declarar DEV_READY_FOR_QA completo ou aprovação funcional. O resultado parcial está registrado para Coordenação e QA; nenhum ensaio real foi executado.

- Guardas PATH/absoluto/subprocessos e rede isolada verificadas antes de 10/10 testes; execução real e proveniência operacional permanecem não comprovadas.

- Achado QA de magic ustar: exigidos bytes `ustar\0` e versão `00`; três negativos com checksum válido e teste positivo passaram na suíte isolada 11/11. O snapshot QA anterior requer nova revisão. Extração parcial e concorrência em ancestrais permanecem limitações; fixtures não provam origem operacional.

- Revisão do achado de ordem: nenhum create/start quando política/ID/major/fonte divergem; teste positivo usa política de fixture. Readiness PG não equivale a health da aplicação; timeout, disco/cópia, colisão e interrupção são simulações. SIGKILL, custódia real, daemon e origem seguem não comprovados.

- Política movida da dependência administrativa para diretório controlado no workspace; loader com hash/decisão separados, dono, permissões e symlinks testado em fixtures. O usuário/checkout continuam fronteira de confiança; hash não autentica origem. 17/17 sob guardas.

- Corrigida remoção recursiva da `.maestro` compartilhada. Criação exclusiva, identidade, colisão, falhas e preservação de sentinela/política foram exercitadas no snapshot sob guardas. Conferência e remoção não são atômicas contra substituição concorrente; não foi executado contra o checkout real.

- Observador é código confiável, não sandbox; timeout não cancela subprocessos nem bloqueio síncrono. Payload não inclui env/senhas, mas workdir contém env sintético. Ensaio real anterior não valida o novo hash; QA deve revisar.


## Adoção staging — continuidade DEV

Review DEV: sem Compose na troca, política/hash externos, payload privado 0600, NoCopy, retenção por ID, pending e rechecagem antes de receipt. Interrupções SIGKILL de processo foram simuladas; não prova durabilidade após queda do host. Imagem/claims e Docker API reais não foram exercitados; QA deve revisar domínio Docker, segurança, concorrência e recuperação independentemente.

## Correção de fotografia após revisão QA

Executor revalida Config+HostConfig, Mounts e Networks da cápsula e da inspeção atual diretamente contra a política, antes dos efeitos. Reprodução sintética da alteração conjunta para cada seção bloqueou sem stop; runner isolado 92/92. Evidência e hashes atuais em `.maestro/nxgest-team/CT011-ADOCAO-STAGING-DEV-RESULTADO.md`. Reteste independente QA pendente; sem aprovação operacional.

## Divergência de ExposedPorts observada em staging

Correção local limitada à allowlist das duas representações exatas e aos testes de cápsula. Inclui caminho integrado dublado com a representação informada e negativos de porta extra/UDP com política correspondente, sem alterar bindings ou fingerprint. Runner isolado 92/92; evidências e hashes em `.maestro/nxgest-team/CT011-ADOCAO-STAGING-DEV-RESULTADO.md`. DEV_READY_FOR_QA para reteste independente; sem operação real ou aprovação QA.

## BA10 — progresso local 2026-11-13

Implementação parcial, não DEV_READY_FOR_QA. Núcleos de admissão/protocolo não integrados, simulação de captura e reconciliação somente sintética; 14/14 testes e tipagem em isolamento. Ver `.maestro/nxgest-team/CT011-BA10-DEV-RESULTADO.md` para hashes, limites e pendências dos critérios QA. Nenhuma operação real, aprovação QA ou alteração de rollback.

## BA10 — continuidade local (parcial)

POST/DELETE de anexos instrumentados parcialmente; provas de cobertura global e canal privado seguem ausentes. Política de metadados, journal e comparação de cópia/restore são apenas fixtures; 25/25 testes isolados, sem socket/serviço real. Não DEV_READY_FOR_QA. Detalhes e hashes: `.maestro/nxgest-team/CT011-BA10-DEV-RESULTADO.md`.

## BA10 — continuidade adicional

12 handlers parcialmente instrumentados, sessão e framing apenas com dublês e journal/barreira em fixture. Suite guardada 36/36; não DEV_READY_FOR_QA. O ACK em memória não é prova operacional e um quadro enviado não é revogado; faltam peer real, reobservação, escritores e integração backup/restore. Ver `.maestro/nxgest-team/CT011-BA10-DEV-RESULTADO.md`.

## CD pós-baseline — revisão parcial

Integração de staging em andamento; não DEV_READY_FOR_QA. O executor tem cobertura sintética de falhas por fase, mas faltam classificação de recursos, revisão da topologia, cadeia de atestação fim a fim, negativos de replay/expiração e testes completos CDP-01–12. Produção posterior permanece NO-GO até BA10/rollback verificáveis. Evidência e matriz: [[CD-POS-BASELINE-DEV-RESULTADO]]. Nenhuma aprovação funcional/operacional é alegada.

## CD pós-baseline — recursos e cadeia sintética

Classificação por labels e journals, validação de topologia e testes sintéticos ampliados; permanecem incompletos recursos fora do filtro, cadeia integral, durabilidade e produção/rollback BA10. Ver matriz e evidências em [[CD-POS-BASELINE-DEV-RESULTADO]]. Não DEV_READY_FOR_QA.

## CD pós-baseline — cadeia e classificação ampliadas

Executados 18 cenários isolados com cadeia sintética efetiva e dublês. A enumeração cobre labels de staging e volume; participantes relevantes da rede/projeto fora desse escopo, durabilidade e BA10/rollback operacional ainda não foram demonstrados. Permanecer NÃO DEV_READY_FOR_QA; ver matriz e hashes em [[CD-POS-BASELINE-DEV-RESULTADO]].

## CD pós-baseline — participantes, política v2 e recuperação local

DEV_READY_FOR_QA para o recorte local de rede/projeto e recuperação sintética: 24 cenários isolados passaram, hashes NXG-036 e BA10 preservados. QA deve revisar independently o contrato de 22 campos e fingerprint; não se afirma durabilidade de host nem backend real. Gate CD global permanece incompleto: rota operacional posterior C4/BA10/rollback ainda ausente e produção NO-GO. Evidência: [[CD-POS-BASELINE-DEV-RESULTADO]].

## Produção posterior — revisão DEV parcial

Composição de origem e preflight de leitura testados em fixture; BA10/rollback operacional e integração ao fluxo protegido seguem NO-GO, sem `DEV_READY_FOR_QA` global. Os 33 arquivos staging, NXG-036 e BA10 foram conferidos. Ver [[CD-PRODUCAO-POSTERIOR-DEV-RESULTADO]].

## 20/11/2026 — publicação automática: evidência operacional

Execução concentrada no Solucionador: PR49/50/51 integradas, CI44764236119, staging44765108964 e CD44765426852 success. SHA f804aaf6702a00dab522afa88758e2b70e01a8dc e mesma imagem8da0c59…ec3e4bf em ambos ambientes, recibos/atestações e finalização conferidos, health/DB conectados e ausência de pending/active. Inclui7 testes de fingerprint aprovados e revisão QA consultiva da reconciliação intermediária; não declara aprovação funcional integral do pai nem GO de BA10/backup/rollback. Approvals preservados e policies válidas até23/11/2026 23:59:59UTC. [Resultado e evidências](../../../../../../.maestro/nxgest-team/solucionador/RESULTADO-DEPLOY.md).
