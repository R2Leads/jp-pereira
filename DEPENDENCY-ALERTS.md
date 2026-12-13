# Alertas de dependências

Atualizado em 2026-12-13. Versões verificadas no registry npm e alertas consultados via `npm audit`.

## Corrigidos nesta alteração

| Dependência | Resolução | Observação |
| --- | --- | --- |
| `unzipper` | `0.12.5` | Override restrito a `exceljs`; `0.12.4` ainda tinha aviso. |
| `next` | `16.4.5` | Atualização direta e alinhamento de `eslint-config-next`. |
| `nodemailer` | `10.6.5` | Atualização direta. |
| `cross-spawn` | `7.1.1` | Override na mesma major. |
| `js-yaml` | `4.3.3` | Override na mesma major. |
| `flatted` | `3.5.0` | Override na mesma major. |
| `minimatch` | `11.0.10` para consumidores que pedem `^10` ou `^11` | Evita `11.0.8`, que já tem aviso posterior; consumidores que pedem `^3` e `^5` mantêm suas majors. |

## Avisos adicionais e residuais

O `npm audit` atual retorna cinco entradas moderadas na cadeia `exceljs@4.4.0 → archiver@5.3.2 → archiver-utils@2/3, zip-stream@4 → glob@7.2.3`. Os registros são `archiver`, `archiver-utils`, `exceljs`, `glob` e `zip-stream`; são alertas transitivos da cadeia de geração de arquivos, separados dos oito pacotes alvo do hPanel.

`archiver-utils` usa `glob.sync`; `rimraf@2` (dependência de `fstream`, usado por `unzipper`) usa a API callback e `glob.sync`. Substituir esses `glob@7` por `glob@14.0.8` quebra compatibilidade. `exceljs@4.4.0` continua sendo a versão publicada mais recente e fixa `archiver@5` e `unzipper@^0.10.11`; o override de `unzipper` corrige o caminho de extração do importador, mas não remove os avisos da cadeia de geração de arquivos.

O build, lint e testes cobrem o uso efetivo do importador, mas não homologam os métodos de exportação do ExcelJS. A resolução completa desses cinco registros requer atualização upstream compatível do ExcelJS/Archiver ou substituição avaliada dessa dependência.
