# Brasa · Projeto técnico

**Estado** — arquitetura proposta para implementação. Consulte o [PRD](PRD.md), o [grafo de entregas](ROADMAP.md), as [regras de trabalho](AGENTS.md) e a [matriz de validação](docs/VALIDACAO.md). Componentes, comandos e interfaces a seguir descrevem o destino do projeto.

<a name="s1"></a>
## S1 · Arquitetura e fronteiras

Windows x64, Rust estável fixado no repositório, edição 2024, alvo `x86_64-pc-windows-msvc`. O binário de aplicação reúne CLI, janela, bandeja e overlay. A integração do jogo é passiva. O coletor de quadros é um processo externo opcional. O controle de GPU tem supervisor independente da janela.

```mermaid
flowchart TD
    U["Painel e CLI"] -->|"seleção e comandos"| E["Sessão Rust"]
    E -->|"somente leitura"| W["Windows e DXGI"]
    E -->|"amostras"| A["Worker de sensores"]
    E -->|"eventos CSV"| P["PresentMon"]
    E -->|"snapshots"| V["Histórico e overlay"]
    U -->|"proposta local"| G["Supervisor de ajustes"]
    G -->|"estado e prazo"| J["Diário de recuperação"]
    G -->|"operação autorizada"| H["Worker de ajustes"]
    A --> D["API pública do driver"]
    H --> D
```

As setas representam pedidos e dependências. O overlay lê snapshots produzidos pela sessão. Não há canal do jogo para o supervisor. Se o painel cair, o supervisor ainda detém o estado anterior. Se o Windows ou o driver pararem, só a reavaliação posterior poderá determinar se houve recuperação.

| Pacote proposto | Responsabilidade e limite |
| --- | --- |
| `brasa-core` | Tipos, relógio abstrato, contratos de leitura e política pura. Sem FFI, arquivos ou dependência do Windows. |
| `brasa-win` | DXGI, contadores, sessão, DPI, atalhos, arquivos e handles com ciclo de vida RAII. |
| `brasa-providers` | Módulos AMD, NVIDIA e Intel, resolução de versões, encapsulamento de ABI. Escrita em alvo separado com exposição mínima. |
| `brasa-worker` | Processo descartável de acesso ao fornecedor. Papel de leitura ou de ajuste escolhido pelo processo pai. O worker de leitura não registra setters. |
| `brasa-engine` | Agendamento, canais limitados, snapshots imutáveis, alertas e histórico. |
| `brasa-capture` | Execução restrita do PresentMon, normalização dos eventos, cálculo e comparação. |
| `brasa-store` | Preferências, perfis, exportações, migrações e arquivo de recuperação. |
| `brasa-guard` | Processo local com política final de autorização, máquina de estados, watchdog e recuperação. |
| `brasa-ui` e `brasa-overlay` | Interface egui/eframe, interação acessível e superfície Win32 externa. Sem acesso direto aos setters. |
| `brasa` e `brasa-sim` | Entrada do aplicativo e dispositivos sintéticos. O simulador nunca carrega um backend físico. |

Criar os pacotes conforme recebam comportamento e testes. Começar com o binário e o domínio. As integrações usam [windows-rs](https://github.com/microsoft/windows-rs) e [egui/eframe](https://github.com/emilk/egui). Sem runtime JavaScript, serviço permanente, driver de kernel próprio ou dependência de RTSS. PresentMon e componentes nativos já fornecidos pelos fabricantes são dependências externas identificadas, não código de aplicação Rust.

<a name="s2"></a>
## S2 · Identidade e contratos

Enumerar via DXGI, registrar LUID no contexto do boot, fabricante, dispositivo, subsistema, revisão e tipo de adaptador. Consultar versão do driver e dados corroborantes por APIs de dispositivo do Windows. Correlacionar com a API do fornecedor por atributos comuns, validando unicidade. Usar uma chave local opaca. Nunca persistir um LUID como único vínculo entre boots nem inferir dispositivo por posição ou nome amigável.

Uma descoberta gera uma época. Mudança de dispositivo, sessão, driver ou retomada invalida handles, propostas, amostras e seleção ambígua. Reconciliar novamente. Duas placas idênticas e indistinguíveis podem ser listadas, mas exigem identificação confiável antes de qualquer ajuste. Chaves derivadas de identificadores permanecem locais.

| Contrato | Campos conceituais | Invariante |
| --- | --- | --- |
| `AdapterRef` | chave local, época, LUID opcional, fabricante, modelo, driver | A época em toda proposta coincide com a descoberta atual. |
| `MetricKey` | adaptador, provedor, sensor, escopo, unidade | Potência do chip e potência da placa são séries distintas. |
| `Sample<T>` | chave, sequência, instante QPC, qualidade, valor opcional | Zero é válido. Ausência e erro não são números. |
| `Capability` | operação, modo, faixa, passo, unidade, leitura, restauração, evidência | Suporte divulgado pelo SDK não concede permissão de escrita. |
| `Proposal` | alvo, época, revisão esperada, campos tipados, prazo, identificador | A UI não escolhe o caminho da biblioteca, o método nativo nem o destino do IPC. |
| `Readback` | configuração solicitada, configuração relida, diferença, tolerância e origem | Comparar configurações equivalentes. Clock observado em carga não prova alteração do estado solicitado. |

Normalizar internamente para bytes, milésimos de watt, MHz com precisão declarada, milivolts, milésimos de grau Celsius, RPM e percentuais com representação fixa. Preservar a unidade original para round-trip. Não misturar deslocamento, valor absoluto e porcentagem. Operar com aritmética verificada e rejeitar overflow, NaN e infinito na entrada.

<a name="s3"></a>
## S3 · Aquisição, isolamento e replay

- Interfaces de leitura oferecem `discover`, `capabilities` e `sample`. Um fornecedor recebe pedidos serializados na thread de sua ABI. Expiração de chamada nativa não cancela a DLL de forma confiável. Isolar a chamada em processo recuperável e limitar tentativas.
- Por padrão, amostrar a 1 Hz com janela visível e em bandeja. Ajustar cada fonte à taxa suportada. Prazo crítico de um ensaio depende da operação e é validado antes da escrita. Ausência de sensor essencial elegível impede o teste.
- Publicar o último snapshot por canal de capacidade um para a UI. O histórico mantém 15 minutos por série com limite de amostras e bytes. O fluxo de quadros usa fila independente, inicialmente até 8.192 eventos. Medir descartes por origem e assinalar trecho incompleto. O supervisor usa canal separado de prioridade e nunca depende do consumidor de gráficos.
- Classificar cada valor como atual, vencido, indisponível, negado ou falha. Sem amostra nova por três períodos, sinalizar vencimento no painel. Um prazo de segurança mais restrito tem precedência. Em erro transitório, incrementar recuo até 30 s apenas para telemetria passiva. Uma sessão de ajuste não aguarda esse recuo.
- Medir intervalos por [QueryPerformanceCounter](https://learn.microsoft.com/en-us/windows/win32/sysinfo/acquiring-high-resolution-time-stamps) e frequência associada. UTC só rotula exportações. Segmentar a série em suspensão, troca de origem ou mudança de época.
- Em Windows, usar deltas de tempos do sistema para CPU, estado de memória física para RAM e contadores por adaptador quando expostos. [QueryVideoMemoryInfo](https://learn.microsoft.com/en-us/windows/win32/api/dxgi1_4/nf-dxgi1_4-idxgiadapter3-queryvideomemoryinfo) informa uso e orçamento do processo. Para utilização global de VRAM usar fonte de escopo global explicitamente identificado. Agregações de engines devem declarar o método ou preservar séries independentes.

### CLI e dados de teste

| Interface prevista | Resultado |
| --- | --- |
| `brasa --version` e `brasa --help` | Identificar build e modos disponíveis sem carregar bibliotecas de fornecedor. |
| `brasa doctor --json` | Inventário sanitizado de fontes, capacidades e motivos de indisponibilidade. Zero alterações. |
| `brasa monitor --adapter <id> --duration 60 --format csv` | Ler a placa selecionada durante 60 s. Dados em stdout e diagnósticos em stderr. JSON também disponível. |
| `brasa replay <arquivo>` | Reproduzir apenas dados locais validados, relógio sintético e indicação permanente de simulação. |
| `brasa --safe-mode` | Ignorar autoativação, preservar diário e bloquear ajustes normais. Mostrar opções de recuperação após conferir a identidade. |

Uma fixture inclui `schema_version`, origem sintética ou sanitizada, dispositivos, unidades, frequência do relógio, eventos ordenados e resultado esperado. Limitar tamanho, número de entradas e profundidade. Testar sequências de tempo inválidas, permissões, falhas em cada chamada e divergências na leitura posterior. A CLI pública da v1 não aplica ajustes em hardware.

<a name="s4"></a>
## S4 · Integração com fabricantes

| Caminho | Implementação pretendida | Regra de suporte |
| --- | --- | --- |
| Radeon | [ADLX](https://github.com/GPUOpen-LibrariesAndSDKs/ADLX) como primeira consulta. Avaliar [ADL](https://github.com/GPUOpen-LibrariesAndSDKs/display-library) para lacunas em Polaris. | Consultar a operação específica em [IADLXGPUTuningServices](https://gpuopen.com/manuals/adlx/adlx-sdk-references/adlx-interfaces/gpu-tuning/iadlxgputuningservices/). Se necessário, confirmar versão e contrato Overdrive legado no SDK escolhido. |
| GeForce | [NVML](https://docs.nvidia.com/deploy/nvml-api/latest/nvml-api-reference.html) para o subconjunto disponível. Avaliar [NVAPI](https://developer.nvidia.com/nvapi) pública em Windows. | Consultar cada sensor individualmente. Disponibilidade em GPU profissional não prova disponibilidade no modelo doméstico. |
| Intel | [IGCL](https://github.com/intel/drivers.gpu.control-library) para telemetria e capacidades x64. | Separar Arc discreta e integrada. Identificar memória compartilhada e fontes de potência de pacote. |
| Genérico | Windows e [DXGI](https://learn.microsoft.com/en-us/windows/win32/api/dxgi/ns-dxgi-dxgi_adapter_desc) | Manter monitoramento reduzido, sem alteração de GPU. |

Gerar ou manter bindings Rust mínimos a partir das interfaces C publicadas, conforme os termos da versão fixada. Verificar ABI, tamanho, alinhamento, versão de estrutura, convenção de chamada, propriedade de ponteiros e tempo de vida com testes. Restringir `unsafe` à fronteira, documentar as condições de segurança e impedir unwinding através de FFI. Soltar interfaces antes de descarregar a biblioteca.

Nunca carregar DLL indicada por um perfil. Resolver caminho de instalação confiável do driver ou diretório de sistema e restringir a busca de dependências conforme [orientação do Windows](https://learn.microsoft.com/en-us/windows/win32/dlls/dynamic-link-library-security). Registrar origem e licença por versão. Não redistribuir binários de fornecedor sem verificar autorização para aquele componente.

### Decisões por operação na RX 580

1. **Potência** — faixa, base, incremento e unidade são dados do backend. Usar a configuração para releitura, nunca o consumo instantâneo.
2. **Ventilação** — preferir curva executada pelo controlador da placa. Preservar modo, pontos, histerese e parada quando disponíveis. Exigir pontos de temperatura estritamente crescentes e atuação não decrescente, dentro dos limites documentados. Sem curva autônoma recuperável, manter leitura. Não emular refrigeração em loop dependente da janela.
3. **Núcleo e memória** — preservar estados de desempenho, offsets, limites e campos interdependentes. Inicialmente alterar um domínio por vez. Proibir conversão implícita entre taxa efetiva de memória e frequência.
4. **Tensão** — reduzir somente quando for possível determinar direção, semântica de cada estado, unidade e vínculo com frequência. Bloquear aumento e mudanças simultâneas incompatíveis. Nenhum valor universal de mV, MHz ou temperatura.

Cada transação escolhe um backend e conserva-o até terminar. Ausência de suporte em um provedor jamais causa tentativa de escrita silenciosa em outro. O aviso de risco segue a [documentação de ajustes da AMD](https://gpuopen.com/manuals/adlx/adlx-sdk-references/adlx-interfaces/gpu-tuning/).

<a name="s5"></a>
## S5 · Interface e interação

A UI principal usa egui/eframe, um modelo de apresentação desacoplado do dispositivo e integração de acessibilidade via AccessKit quando suportado. Testar tecnologias assistivas no Windows. Preferir fundo grafite, tipografia do sistema, séries distinguíveis por nome e padrão, acento cobre para a ação principal e indicação de risco com texto. Evitar imitar skins, imagens e nomes de outros produtos. Respeitar preferências de redução de movimento, alto contraste e escala do sistema.

| Área | Ações e estados mínimos |
| --- | --- |
| Visão geral | Selecionar placa, conferir origem e idade da leitura, fixar métricas, comparar séries, habilitar alerta, pausar a inspeção sem parar o supervisor. |
| Ajustes | Expor capacidade e motivo de recusa. Editar tabela e curva sincronizadas. Prévia com antes/depois. Contagem regressiva por relógio do supervisor e acesso permanente à reversão. |
| Jogos | Selecionar janela, configurar overlay e atalhos, mostrar fonte de dados, iniciar e encerrar captura. |
| Sessões | Reabrir e comparar duas execuções, inspecionar picos, diferenças de condições, qualidade e amostras perdidas. Exportar ou apagar. |
| Perfis | Persistir uma cópia da configuração, importar com revisão, associar ao jogo, mostrar conflitos de dispositivo. |
| Preferências e diagnóstico | Idioma, tema, bandeja, atalhos, taxa, pasta de dados, coleta opcional, verificação de atualização, modo seguro e relatório revisável. |

Modelo da tela derivado de snapshots, nunca de chamadas FFI no loop gráfico. Atualizar texto a até 4 Hz por padrão e gráficos somente quando necessário. Respeitar teclado, leitor de tela, restauro de foco, nomes de controle e unidades verbalizáveis. Oferecer tabela como alternativa ao arraste. Se a tentativa de manter chega depois do prazo, a resposta do supervisor prevalece. Em bandeja, parar a pintura da janela oculta. O comando **Sair** libera atalhos e aguarda a conclusão ou a sinalização explícita da recuperação.

<a name="s6"></a>
## S6 · Quadros e benchmarks

A primeira integração usará [PresentMon Console](https://github.com/GameTechDev/PresentMon/blob/main/README-ConsoleApplication.md) fixado por versão e SHA-256. O componente pode ser incluído após revisão da distribuição. Quando ausente, mostrar como obter a versão prevista. Não executar um binário arbitrário fornecido por perfil. Avaliar integração direta com SDK apenas se o transporte de dados exceder o orçamento medido.

### Ciclo da captura

1. Associar PID, instante de criação e janela selecionada. O usuário escolhe o jogo. Uma nova instância ganha uma nova sessão.
2. Iniciar o auxiliar via API de processo, sem shell, com argumentos tipados. Validar no release fixado as opções `--process_id`, `--session_name` exclusivo, `--output_stdout`, `--no_console_stats` e `--qpc_time`. Solicitar tipo de quadro somente quando disponível. Não interromper sessões ETW de terceiros.
3. Em caso de [permissão insuficiente](https://github.com/GameTechDev/PresentMon#troubleshooting), oferecer explicação e modo de sensores. Não adicionar usuários a grupos, modificar sistema ou solicitar elevação automática.
4. Drenar stdout e stderr separadamente. Impor limites de linha, validar cabeçalho e semântica de cada versão. Alinhar QPC dos eventos com sensores. Registrar o atraso de recepção, sem usá-lo como intervalo de renderização.
5. Escolher a cadeia de apresentação principal por janela e volume sustentado de eventos válidos. Permitir correção manual. Segmentar troca de cadeia, troca de PID, pausa, retorno e perda da fonte. Excluir UI e overlay do Brasa.
6. Parar somente o auxiliar e a sessão pertencentes ao Brasa. Fechar o arquivo com totais de eventos, perdas, segmentos e motivo do fim. Em interrupção, preservar o arquivo parcial como tal.

### Definição reproduzível das métricas

Considerar intervalos positivos finitos em milissegundos, na mesma cadeia e no mesmo segmento após aquecimento. A série de FPS apresentados usa `MsBetweenPresents` quando documentado para a versão. FPS exibidos exigem intervalos de exibição válidos, como `MsBetweenDisplayChange`, ou equivalente validado. Não usar `CPUStartQPC` como se fosse o momento de exibição. Separar quadros gerados apenas se identificáveis. Quando um campo faltar, indicar indisponibilidade. Não remover um pico longo só por ser um valor extremo.

| Métrica | Definição da versão 1 |
| --- | --- |
| FPS médio | `1000 × n / soma(dt_ms)`. Não calcular a média dos FPS instantâneos. |
| 1% low | Exigir pelo menos 100 intervalos. Selecionar os `ceil(0,01 × n)` maiores tempos e dividir 1000 pela média deles. |
| p95 e p99 de frametime | Ordenar intervalos em ordem crescente e escolher a posição `ceil(p × n)`, indexada a partir de 1. Indicar amostra insuficiente abaixo de 20 e 100 intervalos respectivamente. |
| Comparação A/B | Informar `B − A` e `100 × (B − A) / A`. Sem variação relativa se A for zero. Menor tempo de quadro e maior FPS são sentidos favoráveis. |

Caso de referência com 99 intervalos de 10 ms e um de 50 ms. A soma é 1.040 ms, FPS médio ≈ 96,153846, 1% low = 20 FPS e p99 = 10 ms. O pico de 50 ms permanece no gráfico. A definição do 1% low acompanha a exportação para evitar comparação silenciosa com definições diferentes.

Salvar localmente metadados da sessão, configuração, relógio, versão do cálculo e arquivos de amostras estruturadas. Com registro desligado, preservar somente o histórico em memória. Com registro ligado, impor limites e encerrar de forma explícita antes de esgotar espaço. Em relatórios CSV, escapar campos de texto potencialmente interpretados como fórmulas sem alterar números negativos legítimos.

<a name="s7"></a>
## S7 · Overlay independente

Usar janela Win32 em processo do Brasa, sem ativação, com composição transparente pelo Windows, Direct2D e DirectWrite. Prototipar janela em camadas com superfície BGRA pré-multiplicada, estilo de ferramenta e `WS_EX_NOACTIVATE`. Validar o encaminhamento real de mouse, teclado e foco para outra aplicação. Um [estilo de janela](https://learn.microsoft.com/en-us/windows/win32/winmsg/extended-window-styles) isolado não serve como prova de passagem de cliques.

Acompanhar retângulo cliente, DPI por monitor, visibilidade, minimização e troca de primeiro plano. Configurar posição e escala a partir da janela principal. Renderizar até 10 Hz por padrão, desacoplado do FPS do jogo. Reutilizar recursos de desenho. Invalidar ao perder o dispositivo, recriar e suspender se indisponível. Testar pelo menos janela e janela sem bordas. Em modo exclusivo, desktop protegido, aplicação incompatível ou competição com outro overlay, oferecer ocultação e continuar em modo de captura se possível. Nunca inserir DLLs no processo do jogo ou interferir em proteções.

<a name="s8"></a>
## S8 · Controle da placa e autorização

O executável normal inicia sem autoridade de ajuste ativa. Uma ação explícita abre o supervisor do usuário. Ele mantém a política e controla o ciclo do worker autorizado. O binário de leitura não registra comandos de escrita. O build de bancada é separado da publicação. Uma chave em arquivo de preferências não altera a lista de controles confiáveis.

**Dois contextos de execução**

- **Bancada** — operador presente, sessão explicitamente habilitada, build identificado e revisão do protocolo. A consulta, o estado anterior e a via de recuperação precisam estar disponíveis. Primeiro executar a simulação e o percurso de leitura completo.
- **Distribuição** — além das condições gerais, exigir entrada verificada vinculada à combinação fornecedor, modelo, variante, versão de driver, API, versão do backend e operação. Qualquer combinação nova volta a leitura até revalidação. Sem arquivo de exceção editável pelo usuário.

**Transporte local** — usar named pipes com [descritor de segurança explícito](https://learn.microsoft.com/en-us/windows/win32/ipc/named-pipe-security-and-access-rights), SID de logon, clientes remotos rejeitados, identificação mútua de processo e sessão e capacidade efêmera entregue por handle herdado restrito. Não registrar o segredo. Limitar mensagens a 64 KiB e validar versão, sequência, identificador de transação, validade e época. Rejeitar replays e pares estranhos. A ACL do mesmo usuário não protege contra comprometimento total da conta.

| Comando | Efeito permitido |
| --- | --- |
| `Inspect` / `Preview` | Ler capacidades e calcular prévia. Nenhuma escrita física. |
| `BeginTest` | Validar novamente, adquirir exclusividade e começar transação com estado anterior durável. |
| `Heartbeat` | Confirmar presença do cliente sem estender o prazo de confirmação. |
| `Keep` | Converter o teste em sessão supervisionada se o prazo ainda estiver aberto e a configuração permanecer válida. |
| `Revert` / `EndSession` | Solicitar restauração idempotente do estado anterior. |
| `Recover` | Reconciliar pendência com placa e configuração verificadas mediante ação local. |

Revalidar em cada mutação a identidade física, a época, o modo, os intervalos, a leitura atual, o suporte à reversão e o estado exclusivo. Usar exclusão por adaptador entre instâncias do Brasa. Outro utilitário pode operar fora desse bloqueio. Ao detectar divergência externa, parar e solicitar reconciliação em vez de disputar o controle. O protocolo não aceita comandos de shell, caminho de biblioteca, endereço físico, ponteiro, handle arbitrário ou escrita direta em registrador.

<a name="s9"></a>
## S9 · Máquina de estados e recuperação

```mermaid
stateDiagram-v2
    [*] --> Leitura
    Leitura --> Previa: editar
    Previa --> Leitura: descartar ou rejeitar
    Previa --> Preparada: validar e persistir estado anterior
    Preparada --> Teste: aplicar e verificar
    Preparada --> Restaurando: falha parcial
    Teste --> Mantida: confirmar no prazo
    Teste --> Restaurando: prazo ou cancelamento
    Mantida --> Restaurando: sair ou perder supervisão
    Restaurando --> Leitura: estado anterior verificado
    Restaurando --> Pendente: resultado incerto
    Pendente --> Leitura: estado anterior reconciliado
    Pendente --> Restaurando: recuperação autorizada
```

1. Antes da primeira mutação, adquirir exclusividade e capturar todos os campos que podem ser afetados, seus modos, dependências, revisão do driver e identidade. Se a captura for incompleta, negar. Persistir um diário com formato versionado, identificador, estado anterior, plano e etapa antes de chamar o worker. Fazer flush e substituição atômica, preservando a cópia íntegra anterior.
2. Revalidar a revisão esperada imediatamente antes de cada chamada. Registrar intenção antes de cada etapa e resultado depois. Em resposta perdida, assumir efeito possível. Proibir novas chamadas concorrentes enquanto a antiga puder terminar no driver.
3. Guardar prazos separados para execução do worker e decisão humana. Inspecionar a configuração após a operação. Usar tolerância somente quando documentada. Se corresponder, abrir prazo monotônico de 15 s no supervisor. A UI só reflete o tempo restante. No limite ou depois dele, a reversão vence a disputa com a confirmação.
4. Enquanto o teste ou o ajuste mantido existir, enviar heartbeat a cada 500 ms. Três segundos sem sinal do cliente iniciam a recuperação. Sensores críticos vencidos, cancelamento e encerramento também iniciam a recuperação. Não depender de nova pintura da janela. O prazo humano nunca é renovado pelo heartbeat.
5. Recuperar o estado anterior na ordem segura definida pelo backend. Considerar campos com resposta perdida e alterações acopladas. Verificar novamente cada modo e valor. Registrar o encerramento antes de remover o diário. Restaurar padrões de fábrica é uma operação diferente e não substitui uma configuração anterior personalizada.
6. Se houver DLL bloqueada, identidade diferente, valor externo inesperado ou resultado impossível de verificar, entrar em pendência. Impedir uma segunda escrita em corrida com a anterior. Conservar o dado essencial e orientar a revisão local. Nunca declarar sucesso por mera ausência de erro.
7. Na partida seguinte, consultar diário incompleto antes de ativar perfis. Se a configuração inicial já estiver presente e for inequivocamente a mesma placa, registrar reconciliação. Nos outros casos, permanecer em modo seguro, mostrar o que falta e exigir recuperação explícita e revalidada. Diário inválido não é executado. Perda de energia ou do próprio supervisor impede garantia absoluta de reversão.

O diário local tem acesso restrito, limites de tamanho e integridade verificável. Tratá-lo como entrada não confiável mesmo após validar o formato. Código de recuperação não aceita parâmetros fora dos limites atuais. O processo de atualização e o desinstalador verificam pendências antes de substituir o mecanismo de recuperação.

<a name="s10"></a>
## S10 · Persistência, perfis e privacidade

Usar diretório por usuário em `%LOCALAPPDATA%\Brasa`. No modo portátil, criar a pasta `data` ao lado do binário mediante indicação explícita e permissão de escrita. Se não for possível gravar o diário, os ajustes ficam indisponíveis. Verificar pendência por usuário e adaptador mesmo entre instalações portátil e instalada. Manter o índice mínimo de recuperação em local único por usuário, informar essa exceção do modo portátil e remover o índice apenas quando resolvido.

| Conteúdo | Retenção e política |
| --- | --- |
| `settings.json` e `profiles/` | Esquema versionado, gravação temporária e troca atômica, backup na migração. Impedir downgrade destrutivo e importação de comandos, segredos e permissões. |
| `sessions/` | Apenas por solicitação. Separar manifesto de dados de alta frequência. Informar tamanho, permitir exportação, revisão e exclusão seletiva. |
| `recovery/` | Diário por adaptador e sessão, dados mínimos e ACL restritiva. Não incluir em exportações ou limpeza ordinária. |
| `logs/` | Limite inicial de cinco arquivos de 2 MiB, sem credenciais, caminhos completos, títulos de janelas, números de série ou inventário de processos. Diagnóstico compartilhável passa por prévia local. |

Regras de jogo usam identificação do executável escolhida pelo usuário e geração do processo. Para apresentação, a escolha manual da sessão precede a regra do aplicativo em primeiro plano, que precede a preferência padrão. Em empate, solicitar seleção. Não empilhar sessões de escrita quando o foco mudar. Encerrar a sessão vinculada ao fim do processo, recuperar e só então permitir uma nova proposta. Atalhos usam [RegisterHotKey](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-registerhotkey) e tratam colisões sem monitorar a digitação global.

Cadastrar inicialização junto com Windows somente após opção local. O início é de leitura. Abrir perfis salvos não confirma alterações. O aplicativo funciona desconectado. Acesso externo fica restrito a uma consulta explícita de versão ou a links abertos pelo usuário.

<a name="s11"></a>
## S11 · Verificação e desempenho

A [matriz de validação](docs/VALIDACAO.md) define o procedimento de bancada e o contrato de evidências. Distribuir os testes por risco.

| Camada | Casos requeridos |
| --- | --- |
| Domínio | Conversões, arredondamento, perfis, passo e faixa, invariantes de curva, fontes de tempo, estatística e tempo de expiração. |
| Adaptadores | Fixtures, versão de ABI, DLL ausente, limpeza de recursos, múltiplas placas, mudança de driver e erros parciais. |
| Processos Windows | Encerrar separadamente UI, worker e supervisor simulado. IPC inválido, consumidor lento, falta de acesso e retomada. |
| Interface | Automação por acessibilidade e validação de foco, DPI, teclado, bandeja, ausência de dados, gravação de sessão e overlay. |
| Hardware | RX 580 de 8 GB primeiro. Cada controle precisa de estado inicial, aplicado, relido e restaurado, com intervenção supervisionada e ambiente identificado. |
| Distribuição | Instalar, atualizar, simular interrupção, retornar, remover e repetir em Windows limpo. Pacote do ensaio final tem o mesmo hash do publicado. |

Medir o conjunto de processos incluindo auxiliares. Usar uma referência externa idêntica nos dois braços para medir o custo do próprio coletor. Não sustentar alegações de desempenho com valores de uma VM ou com o simulador. Controlar taxa de atualização e limitar filas antes de otimizações específicas de fornecedor.

<a name="s12"></a>
## S12 · Entrega, riscos e evolução

### Fluxo de distribuição

1. Em PR, usar Windows x64 com permissões mínimas, lockfile, lint, testes de domínio e integração sem escrita física. Em CI hospedada, não conectar bancadas reais a código não revisado. Guardar logs com retenção limitada.
2. Em commit candidato, construir uma vez em ambiente controlado. Registrar toolchain, compilador, SDK, hashes, revisão das dependências e fonte de cada binário externo. Gerar inventário de componentes em formato SPDX ou CycloneDX e avisos de licença.
3. Empacotar NSIS por usuário e ZIP portátil. Se houver certificado, aplicar Authenticode antes de calcular os hashes finais. Assinatura do manifesto de atualização e assinatura de código Windows têm objetivos distintos. Documentar com precisão a situação de ambas.
4. Assinar os bytes exatos do manifesto com uma implementação mantida de Ed25519. O manifesto inclui versão de esquema, canal, versão, alvo, nome, tamanho, URL de origem permitida e SHA-256 de cada pacote. Verificar a assinatura com chave pública incorporada antes de confiar nos campos. Prever rotação assinada e recuperação manual. O segredo de produção nunca participa de PRs ou arquivos do projeto.
5. Atualização por iniciativa explícita via GitHub Releases. Recusar esquema, assinatura, canal, versão, origem, tamanho e hash inválidos. Não seguir redirecionamento para destino não permitido. Preparar em área temporária, confirmar ausência de transação ativa e preservar cópia anterior verificada e dados compatíveis. Na primeira abertura mal sucedida, oferecer restauração local. Falha de rede não interrompe o app.
6. Executar validação final com os pacotes imutáveis. Vincular tag ao SHA aprovado, publicar pelos controles de release do projeto e baixar novamente para teste. Se o arquivo mudar, repetir validação. Não expor build de bancada ao público como estável.

### Riscos que alteram o plano

| Observação | Resposta |
| --- | --- |
| A geração Polaris expõe menos operações que o esperado | Preservar leitura e registrar funções indisponíveis. Avaliar a API legada documentada. Reabrir a decisão de escopo se nenhuma mudança for reversível. |
| Uma API exige privilégio elevado ou condições de distribuição incompatíveis | Desativar a operação no fluxo normal. Propor uma decisão técnica específica antes de ampliar privilégio ou embutir componente. |
| Dados de quadros incompletos ou overlay invisível | Exibir o motivo e permitir captura separada quando possível. Não prometer cobertura de todos os jogos. |
| O custo do coletor externo excede R16 | Medir separadamente processo, IPC, renderização e exportação. Comparar o SDK com a mesma entrada antes de trocar a implementação. |
| Conflito com software de ajuste já instalado | Suspender mutações e mostrar os campos divergentes. Manter leitura e evitar repetição automática. |
| Placa sem bancada disponível | Avançar com contratos e simulação. Manter a validação física aberta e a operação desabilitada. |

Registrar mudanças de arquitetura significativas em decisões curtas com motivo, alternativas examinadas, resultado medido e plano de reversão. Atualizar o requisito, a issue e a documentação afetados no mesmo PR.
