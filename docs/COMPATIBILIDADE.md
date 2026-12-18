# Matriz de compatibilidade

**Ainda não há hardware validado.** A tabela inicial lista alvos, investigações e provas exigidas. É proibido inferir suporte a uma família inteira a partir de um resultado pontual. Para registrar uma evidência, siga o [protocolo](VALIDACAO.md).

| Alvo | Operação | Estado inicial | Trabalho |
| --- | --- | --- | --- |
| Windows 10 22H2 e Windows 11 x64 | Leitura genérica, painel e bandeja | Planejado | [B05](https://github.com/Personed/Brasa/issues/6) · [B14](https://github.com/Personed/Brasa/issues/15) |
| Jogo em janela e sem bordas | PresentMon, FPS e overlay | Planejado | [B10](https://github.com/Personed/Brasa/issues/11) · [B12](https://github.com/Personed/Brasa/issues/13) |
| Radeon RX 580 8 GB | Sensores e inventário | Pendente de bancada | [B06](https://github.com/Personed/Brasa/issues/7) · [B21](https://github.com/Personed/Brasa/issues/22) |
| Radeon RX 580 8 GB | Limite de potência | Pendente de bancada | [B23](https://github.com/Personed/Brasa/issues/24) |
| Radeon RX 580 8 GB | Curva de ventoinha e modo original | Pendente de bancada | [B24](https://github.com/Personed/Brasa/issues/25) |
| Radeon RX 580 8 GB | Frequência de núcleo | Pendente de bancada | [B25](https://github.com/Personed/Brasa/issues/26) |
| Radeon RX 580 8 GB | Frequência de VRAM | Pendente de bancada | [B25](https://github.com/Personed/Brasa/issues/26) |
| Radeon RX 580 8 GB | Redução de tensão | Pendente de bancada | [B26](https://github.com/Personed/Brasa/issues/27) |
| NVIDIA GeForce | Sensores e avaliação de controles | Planejado | [B30](https://github.com/Personed/Brasa/issues/31) · [B32](https://github.com/Personed/Brasa/issues/33) |
| Intel integrada | Sensores e memória compartilhada | Planejado | [B31](https://github.com/Personed/Brasa/issues/32) |
| Intel Arc discreta | Sensores e avaliação de controles | Planejado | [B31](https://github.com/Personed/Brasa/issues/32) · [B33](https://github.com/Personed/Brasa/issues/34) |

## Estados e promoção de suporte

- **Planejado / pendente** — trabalho ou ambiente ainda indisponível. Ausência de teste não demonstra incompatibilidade.
- **Simulado** — contrato aprovado com dados sintéticos. Somente o modo de demonstração usa esse resultado.
- **Leitura validada** — sensores identificados e comparados no equipamento especificado.
- **Anunciado pela API** — o driver informa uma possibilidade. O ajuste permanece desativado na distribuição até ser testado.
- **Não suportado na combinação testada** — ensaio registra recusa ou falta de condição necessária. Expor motivo e manter o restante do app disponível.
- **Ajuste validado** — ida, configuração relida e restauração comprovadas em todos os ciclos em um candidato de distribuição. Válido exclusivamente para a combinação exercitada.
- **Regressão / suspenso** — revogar a habilitação, registrar o incidente e exigir nova prova antes da reativação.

## Ao acrescentar evidência

Criar uma linha por operação e combinação observada. Manter o histórico de versões. Incluir o identificador da issue, commit e hash, build do Windows, modelo e variante, driver, backend, versão da interface, operação, modo inicial, estado final, resultado e link sanitizado. Separar a origem de cada sensor. Sem seriais ou dados pessoais.

O arquivo Markdown descreve o resultado para leitores. O aplicativo deve consumir apenas a política revisada, versionada e empacotada junto do binário. Uma alteração na tabela, sozinha, não autoriza acesso ao hardware.
