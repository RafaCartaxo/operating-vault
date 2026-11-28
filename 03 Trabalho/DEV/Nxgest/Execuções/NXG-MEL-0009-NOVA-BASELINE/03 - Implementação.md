# Implementação — nova baseline CT-011

> [!info]- Navegação
> [[00 README|Execução]] · [[01 - Análise|Análise]] · [[02 - Plano de execução|Plano]] · [[04 - Code review|Code review]] · [[03 Trabalho/QA/Nxgest/Demandas/Melhorias/NXG-MEL-0009 Backup recuperavel e rollback do servico/09 - Nova baseline QA|CT-N01–N10]]

## Rodadas

- `scripts/create-schema.mjs` não imprime mais DATABASE_URL.
- `scripts/baseline-evidence-fixture.mjs` fixa emissor/verificador/política de fixture e verifica assinatura Ed25519, validade e vínculo sujeito, retornando `operationalReady:false`; chave e observações são fornecidas pelo teste e não são fonte de confiança operacional.
- `scripts/synthetic-safe-extract.mjs` extrai tar/gzip restrito em diretório sintético vazio; `scripts/synthetic-rehearsal.mjs` orquestra capture/cópia/restore apenas via dublê, com quiescência sintética e identificação de conjunto.
- `scripts/rehearsal-postgres-real.mjs` implementa opt-in, isolamento, limites, captura/restore sintéticos e cleanup por IDs/labels; sem opt-in retorna 78. Testado apenas com runner dublado sob guardas; execução real não autorizada nem comprovada.
- `test-corrections-isolated.sh` inclui novos testes sob as guardas existentes; `docs/engineering/09-BACKUP-ROLLBACK.md` registra limites. Gates operacionais permanecem incondicionalmente NO-GO por falta de adaptador autenticado real.

## Evidências técnicas — não constituem aprovação QA

`.maestro/nxgest-team/ct011-baseline-dev/tests-final.log`: 29/29 testes sintéticos/regressão e auditoria documental sem divergências; guardas PATH, absoluto e subprocessos confirmadas antes, rede isolada. `.maestro/nxgest-team/ct011-baseline-dev/gate.log`: `npm run test:corrections` 5/5, mesmas guardas. `git diff --check` passou; HEAD/WIP preservados.

| CT | Situação técnica local |
|---|---|
| N01 | Parcial: reconciliação/arquivo sintético; sem banco real. |
| N02 | Parcial: rejeita quiescência desconhecida no dublê; não controla escrita real. |
| N03 | Parcial: verificação anterior e associação de cópia dublada; sem transporte real. |
| N04 | **Bloqueado**: execução PostgreSQL real ainda não autorizada nem comprovada; harness preparado com dublês. |
| N05/N06 | Política de fixture com chaves sintéticas verifica emissor/verificador, validade, run, bundle e sujeitos; fonte e verificador GitHub reais não implementados. |
| N07/N08 | Saúde/integridade e fluxo positivo testados somente como fixture; gates reais seguem NO-GO. |
| N09/N10 | Guardas e regressão sintética 29/29; ausência de prova real GitHub/PG. |

Sem Docker CLI/daemon, rede, SSH, dados ou recursos reais; sem commit/push/deploy. Os resultados não são aceites dos CTs pelo QA.

- Após QA_REJECTED: política controlada no checkout com proprietário EUID, hash e decisão fornecidos separadamente associa referência Coordenação/QA, major 16 e ID completo antes de qualquer chamada ao runner; rejeições e ciclo testados com dublês. Loader real sem política bloqueia; política real e origem não foram verificadas. 17/17 na suíte isolada.

- Correção QA reteste 2: teste do loader limpa apenas arquivos de fixture próprios identificados por inode e diretórios criados vazios; snapshot isolado preservou sentinela e política preexistentes, 17/17.

- Observador QA assíncrono opcional antes do cleanup recebe somente cópia congelada de IDs/contexto/caminhos sintéticos; erros bloqueiam e cleanup permanece. 20/20 dublês isolados.


## Adoção staging — continuidade DEV

Código e testes integrados locais; runner isolado 92/92, guardas e rede bloqueada. Política, cápsula, executor, bootstrap, transporte e workflow alterados; hashes, testes por fase e limites no resultado DEV. Nenhum Docker/SSH/API real, commit, push ou deploy.

## BA10 — progresso local 2026-11-13

Implementação parcial, não DEV_READY_FOR_QA. Núcleos de admissão/protocolo não integrados, simulação de captura e reconciliação somente sintética; 14/14 testes e tipagem em isolamento. Ver `.maestro/nxgest-team/CT011-BA10-DEV-RESULTADO.md` para hashes, limites e pendências dos critérios QA. Nenhuma operação real, aprovação QA ou alteração de rollback.

## BA10 — continuidade local (parcial)

POST/DELETE de anexos instrumentados parcialmente; provas de cobertura global e canal privado seguem ausentes. Política de metadados, journal e comparação de cópia/restore são apenas fixtures; 25/25 testes isolados, sem socket/serviço real. Não DEV_READY_FOR_QA. Detalhes e hashes: `.maestro/nxgest-team/CT011-BA10-DEV-RESULTADO.md`.

## BA10 — continuidade adicional

12 handlers parcialmente instrumentados, sessão e framing apenas com dublês e journal/barreira em fixture. Suite guardada 36/36; não DEV_READY_FOR_QA. O ACK em memória não é prova operacional e um quadro enviado não é revogado; faltam peer real, reobservação, escritores e integração backup/restore. Ver `.maestro/nxgest-team/CT011-BA10-DEV-RESULTADO.md`.

## 20/11/2026 — publicação automática: evidência operacional

Execução concentrada no Solucionador: PR49/50/51 integradas, CI44764236119, staging44765108964 e CD44765426852 success. SHA f804aaf6702a00dab522afa88758e2b70e01a8dc e mesma imagem8da0c59…ec3e4bf em ambos ambientes, recibos/atestações e finalização conferidos, health/DB conectados e ausência de pending/active. Inclui7 testes de fingerprint aprovados e revisão QA consultiva da reconciliação intermediária; não declara aprovação funcional integral do pai nem GO de BA10/backup/rollback. Approvals preservados e policies válidas até23/11/2026 23:59:59UTC. [Resultado e evidências](../../../../../../.maestro/nxgest-team/solucionador/RESULTADO-DEPLOY.md).
