# Protocolo de validação

[PRD](../PRD.md) · [SDD](../SDD.md) · [Matriz de suporte](COMPATIBILIDADE.md) · [Issues](https://github.com/Personed/Brasa/issues/1)

Esta página descreve como obter evidência. Nenhum resultado de teste é presumido. O projeto começa na fase de planejamento.

## Qual prova permite fazer qual afirmação

| Prova | Uso permitido | Limite |
| --- | --- | --- |
| CI e replay | Determinismo, cálculos, política de segurança, fluxo simulado e tratamento de erros. | Não prova driver, privilégio efetivo, desempenho ou placa real. |
| Windows x64 | Ciclo de vida, janelas, permissões, IPC, ausência de SDKs, instalador e integração com o sistema. | VM sem passthrough não comprova telemetria ou ajuste de uma GPU física. |
| Bancada física | Comportamento da combinação exata de placa, variante, SO, driver, backend e controle. | Não extrapolar o resultado para outro modelo, operação ou driver. |
| Artefato final | Instalação, assinatura, hash, atualização, desinstalação e vínculo com o código revisado. | Uma compilação nova precisa ser identificada e validada novamente. |

## Registro mínimo

Criar evidências fora da árvore de código. Vincular ao PR um resumo revisado e artefatos acessíveis. Para alegações duráveis, preservar também uma síntese e um hash no projeto ou na release. Não depender apenas de artefatos de CI que expiram.

```text
Issue e requisito
Commit e SHA-256 do pacote
Data, versão do Windows, arquitetura e nível de privilégio
GPU, variante, driver, backend e versão do coletor
Tipo de prova e indicação de dados simulados ou reais
Cenário, pré-condições e passos reproduzíveis
Valores esperados, observados e divergências
Estado anterior, proposta, releitura e restauração quando aplicável
Resultado, limitações, defeitos associados e links sanitizados
```

Inspecionar nomes de usuário, caminhos, seriais, identificadores de máquina, nomes de outros processos, janelas, notificações e credenciais. Recortar ou substituir dados sensíveis antes da publicação. Não anexar relatórios completos de sistema por padrão.

## A. Testes determinísticos e de processo

Usar provedor falso com relógio e armazenamento controláveis. Cobrir pelo menos os seguintes casos na CI e repetir as interrupções de processo no Windows. Um cenário só passa se as chamadas permitidas e o estado final coincidirem com o esperado.

| Caso | Estímulo | Oráculo |
| --- | --- | --- |
| F01 | Abrir UI, arrastar controle, importar perfil, fechar | Zero setters e estado inicial intacto. |
| F02 | Sensor vencido, alvo ambíguo, driver novo ou faixa inválida | Recusa antes de qualquer efeito com razão específica. |
| F03 | Diário indisponível ou disco cheio antes da escrita | Teste cancelado e zero alterações físicas. |
| F04 | Erro após aplicar parte do conjunto | Recuperar campos possivelmente afetados e verificar todos os modos. |
| F05 | Setter retorna sucesso e leitura difere | Não confirmar. Reverter ou registrar pendência se a posse ficar incerta. |
| F06 | Confirmar antes, exatamente no prazo e após 15 s | Aceitar apenas antes. Duplicata não reabre prazo nem reaplica. |
| F07 | Encerrar UI durante teste e após confirmação | Supervisor tenta recuperar sem depender da UI. |
| F08 | Worker bloqueado ou resposta perdida | Sem segunda escrita concorrente. Registrar estado incerto se necessário. |
| F09 | Matar supervisor ou reiniciar a sessão simulada | Próxima abertura segura, diário preservado e zero reaplicação automática. |
| F10 | Outro controlador muda configuração | Registrar divergência e suspender controle sem sobrescrever às cegas. |
| F11 | Falha da própria restauração ou diário corrompido | Pendência explícita e nenhuma nova transação normal. |
| F12 | IPC de outra sessão, repetido, vencido ou excessivo | Rejeição local. Estado atual preservado. |
| F13 | Retomada, remoção da placa ou troca de índices | Época invalidada, sem envio de comando ao novo alvo. |
| F14 | Fila de overlay saturada, frames ausentes ou CSV truncado | Atualização sem travar, perdas visíveis, supervisor independente. |
| F15 | Atualização pendente durante ajuste | Preservar o binário de recuperação até resolução da sessão. |

## B. Ensaio de GPU real

**Pré-condição** — operador presente e autorizado, trabalho salvo, plano de recuperação revisado, versão de bancada identificada e casos de simulação pertinentes aprovados. O ajuste pode causar instabilidade, perda de dados ou dano. Consulte as limitações da [API do fabricante](https://gpuopen.com/manuals/adlx/adlx-sdk-references/adlx-interfaces/gpu-tuning/). Não provocar sobreaquecimento, travamento intencional ou falhas elétricas em equipamento real.

1. Começar por [B21](https://github.com/Personed/Brasa/issues/22). Identificar a variante da RX 580 e o driver. Registrar sensores em repouso e carga conhecida. Comparar com fonte de mesmo escopo, intervalo e unidade. Encerrar o outro controlador antes dos ajustes.
2. Consultar capacidade, estado anterior completo, unidade, passo, campos acoplados, faixa e modo para **uma** operação. Não alterar se não houver como reobter e restaurar o estado ou se faltar um sensor crítico. Interromper diante de comportamento térmico fora das condições do fabricante.
3. Revisar a prévia sem escrita e comprovar a recusa de uma proposta inválida apenas no simulador. Escolher com o operador uma pequena alteração conservadora admitida pela API. Não usar receitas genéricas de tensão, energia ou frequência.
4. Medir configuração anterior e proposta. Solicitar o teste, observar retorno e reler a configuração efetiva. Registrar a medição real separadamente. Um setter que aceita o mesmo valor não prova controle funcional.
5. Ensaiar no mínimo três ciclos independentes com estado inicial conferido entre eles. Usar reversão manual no primeiro, expiração no segundo e confirmação seguida de saída normal no terceiro. Conferir a configuração inicial e campos acoplados ao final de cada ciclo.
6. Se qualquer valor não retornar, interromper a campanha, preservar o diagnóstico e abrir defeito. Manter a função desativada. Recomendar somente procedimentos oficiais do fabricante para recuperação manual. Nunca presumir que reiniciar restaurou a placa.
7. Publicar um resultado por operação. Verificar o candidato de distribuição sem flags de bancada e com uma combinação não permitida em simulação. Só então atualizar a [matriz](COMPATIBILIDADE.md).

## C. Jornada E2E

Executar no Windows 10 22H2 e Windows 11 x64 identificando build, permissões, GPU e formato instalado ou portátil. Incluir usuário comum e ausência do auxiliar de quadros.

| Fluxo | Evidência esperada |
| --- | --- |
| Instalar offline → abrir → escolher GPU → minimizar e sair | Vídeo, versão e confirmação de ausência de processos órfãos. |
| Painel → alerta → pausa → exportação → reabertura | Dados, unidades, idade e lacunas consistentes entre UI e arquivo. |
| Jogo → overlay → Alt+Tab → troca de monitor → atalho | Sem captura de foco ou cliques. Anotar DPI, moldura e modo de composição. |
| Sessões A/B → comparação → exportação → remoção | Recalcular estatísticas fora da UI, conferir retenção e exclusão seletiva. |
| Proposta → manter ou reverter → recuperar | Vídeo ou trilha de estados com configuração inicial e final. Falhas destrutivas somente em simulação. |
| Perfil novo → troca de jogo → reinício | Sem reaplicação física automática. Distinguir dois processos com o mesmo nome. |
| Atualização inválida → atualização íntegra → retorno → remoção | Rejeitar assinatura e hash incorretos, preservar dados e validar ausência de resíduos indevidos. |

Registrar Direct3D, Vulkan e OpenGL separadamente. Incluir modo janela, sem bordas e limitação de tela cheia exclusiva. Se a captura ou o overlay forem bloqueados, registrar o resultado sem interferir no jogo. Usar amostra gráfica própria ou redistribuível e autorizada no pipeline.

## D. Desempenho

- Fixar commit, binários, Windows, perfil de energia, resolução, cena, predefinição, driver e condições térmicas dentro de limites documentados. Registrar processos de medição. Não usar a build de depuração para aceitar R16.
- Coletar uma referência A/A antes dos pares. Medir em seguida A sem Brasa e B com Brasa. Usar o mesmo observador independente nos dois cenários, sessão de coleta exclusiva em nome e cenário reproduzível. Separar custos de bandeja, painel e overlay com captura.
- Para cada cenário, alternar a ordem dos pares, aquecer por pelo menos 60 s e medir 180 s úteis por execução. Exigir ao menos cinco pares válidos. Preservar registros de pares inválidos e explicar toda exclusão.
- Para FPS, calcular por par `100 × (A − B) / A`. Para p99 em ms, calcular `100 × (B − A) / A`. Comparar medianas com R16 e informar intervalo interquartil. Se a variabilidade do controle impedir distinguir o efeito, repetir e classificar como inconclusivo até obter evidência.
- Amostrar CPU normalizada pela máquina, bytes privados, handles, threads e perdas de eventos a 1 Hz. Somar processos por instante antes de calcular percentis. Guardar registros de 10 min em equilíbrio e um ensaio contínuo de 8 h. Verificar também 20 aberturas do processo.
- Entregar tabelas brutas sanitizadas e resumo. Metas e critérios de decisão estão no [PRD](../PRD.md).
