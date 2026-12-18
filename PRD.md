# Brasa · Requisitos de produto

**Planejamento da versão 1.0** · Windows x64 · [Decisões de engenharia](SDD.md) · [Plano de execução](ROADMAP.md) · [Índice no GitHub](https://github.com/Personed/Brasa/issues/1)

## A experiência que queremos entregar

Uma pessoa percebe travadas durante uma partida. Abre o Brasa, escolhe a Radeon que renderiza o jogo e acompanha o tempo de cada quadro, a temperatura e os clocks. Salva uma sessão de referência, testa uma mudança permitida pela placa e repete o mesmo trecho do jogo. Ao comparar as duas sessões, consegue ver se melhorou a estabilidade, quanto variou o consumo e como voltar à configuração anterior.

O Brasa será um aplicativo local de código aberto, com identidade própria e código de aplicação em Rust. A primeira placa de referência é a AMD Radeon RX 580 de 8 GB, família Polaris. Ela é alvo de ensaio. O projeto começa sem suporte físico certificado.

### Para quem

| Pessoa | Decisão que o produto deve permitir |
| --- | --- |
| Jogador com hardware modesto | Identificar se a piora coincide com carga, aquecimento ou picos de tempo de quadro, gastando poucos recursos. |
| Entusiasta | Identificar o que o driver suporta, testar uma alteração isolada, preservá-la durante a sessão ou desfazê-la. |
| Colaborador | Reproduzir um bug com dados sanitizados, validar uma integração sem placa dedicada e publicar uma prova verificável para um modelo real. |

### Entregas e limites

- **Primeiro candidato de leitura** — seleção de GPU, sensores, histórico, alertas, overlay e comparação local. Pode sair antes de qualquer ajuste físico.
- **Candidato com ajustes** — controles com capacidade consultada, ensaiada e restaurada na combinação de hardware e driver documentada. Permitir avanço independente das funções de leitura.
- **Versão 1.0** — jornada completa na RX 580, incluindo pelo menos uma alteração efetiva reversível, perfis, pacotes testados, atualização verificável e documentação. A ausência de suporte a uma função específica deve ser visível.
- **Cobertura adicional** — preparar monitoramento para NVIDIA e Intel. A validação de escrita em GeForce e Arc tem trilhas próprias. Uma família sem evidência permanece fora das promessas públicas de compatibilidade.

O escopo inicial exclui gravação de BIOS, ajuste de CPU/RAM, mudanças de registro para contornar limites, driver de kernel próprio, overclock automático por tentativa e erro, injeção em jogos e métodos para contornar proteções. Gravação de vídeo do jogo, limitador universal de FPS e controle remoto ficam fora da 1.0. A evidência de vídeo dos testes é produzida pela equipe de validação.

## Fluxos essenciais

### A. Primeira abertura e diagnóstico

Iniciar como usuário comum, em português ou inglês conforme o sistema, com seleção manual persistente de idioma. Mostrar primeiro quais adaptadores estão presentes e qual está selecionado. Se houver duas placas, a escolha deve ser inequívoca. Sem sensores do fabricante, manter as leituras disponíveis do Windows. Sem hardware detectado, oferecer diagnóstico e demonstração explicitamente identificada.

### B. Durante uma partida

O usuário seleciona o processo ou uma regra local de jogo. O overlay compacto mostra FPS, tempo de quadro e temperatura quando disponíveis. O modo detalhado acrescenta gráfico de tempo de quadro, uso de CPU/GPU, memória e consumo. O usuário pode mover e configurar a exibição a partir do painel, ocultar por atalho e gravar uma sessão. Se o modo de tela impedir a exibição, a captura continua quando a fonte permitir.

### C. Testar uma alteração e voltar

1. Abrir **Ajustes** e verificar modelo, driver, modo, valor anterior, intervalo e incremento. Um controle indisponível explica o motivo.
2. Editar uma proposta local. O resumo destaca os campos afetados e o risco de instabilidade, perda de dados ou dano ao equipamento. Permitir descartar sem tocar na placa.
3. Solicitar **Testar por 15 s**. Somente uma leitura coerente da configuração efetiva abre a confirmação. Se a UI parar, o supervisor continua a contar o prazo.
4. **Manter** conserva o ajuste apenas na sessão supervisionada. **Reverter**, ausência de confirmação, encerramento da sessão ou falha crítica iniciam uma tentativa de recuperar o estado anterior.
5. Mostrar o resultado da releitura. Se a recuperação ficar incerta, bloquear novas mudanças e orientar o usuário no modo seguro. Uma falha de energia, do driver ou do sistema pode impedir a restauração imediata.
6. Salvar um perfil é uma ação separada. Reiniciar o Windows, importar um arquivo ou abrir um jogo jamais autoriza uma escrita por si só.

### D. Comparar o resultado

Comparar A e B com duração útil, configuração, qualidade da amostra, FPS médio, 1% low, p95/p99 do tempo de quadro e séries de sensores. Exibir a direção da melhora de cada métrica e a variação entre execuções. Alertar se a cena, resolução, API, versão de driver ou fonte de tempo diferir. Descrever correlações sem declarar causalidade a partir de uma única partida.

## Requisitos verificáveis

Os identificadores abaixo permanecem estáveis entre revisões. O [roteiro](ROADMAP.md) cruza cada um deles com as issues correspondentes.

| ID | Função | Critério observável |
| --- | --- | --- |
| R01 | Aplicativo Windows x64 | Abrir instalado ou portátil em Windows 10 22H2 e Windows 11 x64 testados, sem conta, Node, Rust ou SDK de desenvolvimento na máquina do usuário. Mostrar versão e fechar completamente pela bandeja. |
| R02 | Identidade da GPU | Separar adaptadores integrados, discretos e de software. Revalidar associação ao trocar driver ou retomar o sistema. Ambiguidade impede controles físicos. |
| R03 | Sensores | Expor temperatura, carga, clocks, uso de memória, potência, ventoinhas, CPU e RAM conforme disponibilidade. Informar unidade, idade, origem, escopo e motivo de ausência. Zero é uma medição válida. |
| R04 | Dados locais | Histórico circular de 15 minutos por padrão. Gravar sessões por solicitação, exportar intervalo selecionado em CSV/JSON, reabrir offline e excluir apenas os dados escolhidos. |
| R05 | Interface | Navegar por teclado, manter foco visível e distinguir estados por texto e cor. Oferecer alertas com duração e histerese, modo compacto, bandeja, alto contraste e escala de 100% a 200%. |
| R06 | Captura | Selecionar um jogo sem interferir em outro coletor. Permissão negada ou fonte incompatível preserva o painel e orienta a correção. |
| R07 | Estatísticas | Calcular métricas por processo e cadeia de apresentação. Reproduzir exatamente os agregados de referência antes do arredondamento da tela. Informar amostra insuficiente. |
| R08 | Overlay | Mostrar e ocultar métricas em janela e sem bordas, sem roubar cliques ou foco e sem RTSS. Reposicionar após troca de monitor e sinalizar limitações em tela cheia exclusiva. |
| R09 | Benchmarks | Iniciar, parar, aquecer, comparar A/B e exportar. Explicitar perdas, execuções incompletas e diferenças de configuração. |
| R10 | Autorização | Alterar apenas controles com escopo, unidade, estado anterior, limite, passo, ação e restituição verificáveis. Rejeitar propostas inválidas integralmente antes da escrita. |
| R11 | Recuperação | Confirmar por até 15 s, restaurar o estado anterior no encerramento e distinguir retorno confirmado de retorno pendente. Sem sucesso presumido ou reaplicação após falha. |
| R12 | Ventilação | Editar pontos da curva nativa dentro das restrições da placa, preservar o modo original, observar rotação e manter o controle autônomo do hardware. |
| R13 | Energia e frequências | Avaliar limite de potência, núcleo, VRAM e undervolt separadamente. Mostrar valores configurados e medidos em campos distintos. Aumento de tensão fica indisponível. |
| R14 | Perfis | Salvar, importar com prévia, comparar e associar a um jogo. Regras automáticas podem trocar o layout. Uma mudança física sempre passa por confirmação local. |
| R15 | Compatibilidade | Publicar matriz por modelo, variante, Windows, driver, API e ação. Cada função divulgada possui evidência real e limite documentado. |
| R16 | Desempenho | Cumprir os orçamentos abaixo, publicar medições pareadas e investigar regressões de estabilidade e custo. |
| R17 | Distribuição | Entregar instalador, ZIP portátil, hashes, manifesto assinado, inventário de componentes, notas e retorno a uma versão anterior verificada. |
| R18 | Privacidade e origem | Operação offline por padrão, sem envio de telemetria. Excluir segredos e identificadores de relatórios. Verificar procedência, permissões e licenças de componentes antes de distribuí-los. |

## Metas de desempenho da primeira versão

Estes números são critérios propostos de engenharia. Ainda não há medições do produto. Usar a bancada Polaris, CPU de seis núcleos, 16 GB de RAM e cena reproduzível em 1080p. Registrar as especificações reais e qualquer desvio. Medir o conjunto de processos do Brasa, incluindo auxiliares. Os detalhes estão no [protocolo de validação](docs/VALIDACAO.md).

| Situação | Meta inicial | Como decidir |
| --- | --- | --- |
| Abertura a frio | p95 até 3 s | 20 aberturas com o processo encerrado até mostrar seletor utilizável. DLL lenta não bloqueia a janela. |
| Bandeja sem captura, 1 Hz | CPU média até 1% da máquina e memória privada até 100 MiB no p95 | 10 min após estabilizar. Sem redesenho contínuo com janela oculta. |
| Painel, coleta e overlay ativos | Memória privada até 220 MiB no p95 | 10 min em jogo, sem contar o processo do jogo. Publicar custos por processo. |
| Jogo com overlay e captura | Perda mediana de FPS médio até 2% e aumento mediano do p99 de tempo de quadro até 5% | Pelo menos cinco pares válidos A/B com ordem alternada. Repetir se o ruído do controle for maior que o efeito. |
| Sensores a 1 Hz | Idade p95 até 2 s para fontes locais saudáveis | Medir do instante da coleta até a apresentação na UI. Dado vencido não sustenta um ajuste. |
| Estabilidade por 8 h | Nenhuma queda, nenhuma escrita inesperada e nenhum crescimento contínuo de recursos | Comparar janelas estáveis de 10 min no mesmo modo após aquecimento e no final. Investigar crescimento superior a 10% em memória privada ou handles. |
| Recuperação | Zero falso sucesso e zero escrita após bloqueio | Todos os cenários obrigatórios terminam em restauração verificada ou pendência explícita. Uma pendência real impede aprovar aquela operação. |

## Critérios de decisão

- A primeira entrega é útil mesmo sem acesso a APIs de ajuste. Uma placa incompatível nunca perde a possibilidade de monitorar os sensores restantes.
- As funções de hardware exigem evidência por combinação. A recusa documentada pelo driver é um resultado de investigação válido. Uma máquina ausente deixa o ensaio pendente.
- Para chamar a entrega de **1.0 com ajustes**, a RX 580 precisa de ao menos uma alteração efetiva reversível, além da jornada completa de leitura. Se a bancada não comprovar isso, publicar apenas como prévia de monitoramento e reavaliar o escopo explicitamente.
- Cumprir todos os pré-requisitos de [B40](https://github.com/Personed/Brasa/issues/41) e manter visíveis os ensaios complementares ainda em aberto. Nenhuma falha crítica de integridade, segurança ou recuperação pode estar presente nas funções habilitadas.
- A prioridade orienta a ordem de trabalho. O grafo de dependências determina o que bloqueia a entrega. O índice geral acompanha o projeto até a publicação verificada.
