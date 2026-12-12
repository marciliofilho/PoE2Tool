# PoE2Tool — canal de atualizações do Guia do Exilado Fundido

Este repositório hospeda as atualizações do **Guia do Exilado Fundido**, um
overlay de Path of Exile 2 que funde o Guia do Exilado (MIT) com o Chacal
Wiki. Em 12/12/2026, Marcílio afirmou que falou diretamente com o Chacal, que
liberou o uso/alteração da ferramenta para a comunidade; não há licença
escrita no repositório original do Chacal Wiki, então a afirmação fica
registrada como dele.

## Como funciona

- `atualizacoes/latest.json` — manifesto da versão mais nova: versão, notas
  e o patch diferencial (zip só com os arquivos alterados) dividido em
  partes de texto base64, cada uma com tamanho e SHA-256.
- `atualizacoes/vX.Y.Z/parte-NNN.b64.txt` — as partes do patch da versão.

No app, **Configurações → Versão → Verificar agora** lê o manifesto, baixa
as partes, confere os hashes, remonta o patch e se atualiza sozinho,
preservando configurações e progresso. Quem está numa versão antiga demais
para o patch recebe a orientação de baixar o zip completo e usar
**Escolher zip…**.

Versão atual publicada: **v0.9.5** (patch a partir da v0.9.4).
