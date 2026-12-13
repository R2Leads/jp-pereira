# Alertas de dependências

Atualizado em 2026-12-13. Versões verificadas no registry npm e alertas consultados via `npm audit`.

## Corrigidos nesta alteração

| Dependência | Resolução | Observação |
| --- | --- | --- |
| `next` | `16.4.5` | Atualização direta e alinhamento de `eslint-config-next`. |
| `nodemailer` | `10.6.5` | Atualização direta. |
| `cross-spawn` | `7.1.1` | Override na mesma major. |
| `js-yaml` | `4.3.3` | Override na mesma major. |
| `flatted` | `3.5.0` | Override na mesma major. |
| `minimatch` | `11.0.10` para consumidores que pedem `^10` ou `^11` | Evita `11.0.8`, que já tem aviso posterior; consumidores que pedem `^3` e `^5` mantêm suas majors. |

## Troca local candidata e avisos residuais

Nesta branch, `exceljs@4.4.0` e a dependência direta `jszip` foram removidos. `@alosha/xlsx@0.14.0` é a candidata para a rotina XLSX: licença MIT, Node.js `>=22`, leitor e escritor XLSX e dependência de runtime `fflate`. O `npm audit` retorna zero vulnerabilidades e a árvore não contém mais a cadeia `exceljs`/`archiver`/`zip-stream`/`glob`.

Compatibilidade local verificada: modelo vazio com abas, títulos, notas, estilos, larguras e filtro; CEP como texto; modelo anterior; zeros iniciais; comentários do fixture; limite de 2 MB e 500 linhas; fórmulas, dados inválidos e arquivo corrompido; prévia pura sem gravação. `npm test`, `npm run typecheck`, `npm run lint`, `npm run build` e `npm ci --dry-run` passaram nesta branch.

O pacote é recente e tem adoção pública pequena. A integração HTTP que depende do banco local de demonstração não foi executada porque `.demo/access.json` não está presente; não foi verificado banco isolado disponível. Assim, o resultado é um candidato local testado, sem homologação de ponta a ponta com banco. Esta alteração não foi publicada nem implantada.
