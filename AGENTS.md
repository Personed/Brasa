# Como trabalhar no Brasa

Estas instruções cobrem todo o repositório. A missão é entregar um aplicativo aberto em Rust para Windows x64 que meça o desempenho de jogos e permita ajustes de GPU reversíveis e verificáveis, começando pela RX 580 de 8 GB.

## Antes de editar

1. Leia [PRD.md](PRD.md), [SDD.md](SDD.md), [ROADMAP.md](ROADMAP.md) e o [protocolo de validação](docs/VALIDACAO.md). Consulte a [issue central](https://github.com/Personed/Brasa/issues/1) e abra a unidade Bxx em que vai trabalhar.
2. Inspecione branch, HEAD, mudanças locais e PRs em andamento. Preserve trabalho alheio. Não reverta alterações fora do escopo nem force o histórico.
3. Escolha uma issue com dependências atendidas, priorizando P0. Em um checkout inicial, comece por [B01](https://github.com/Personed/Brasa/issues/2). Se já houver implementação, confira os callsites, testes e artefatos antes de repetir trabalho.
4. Identifique o resultado observável, como reproduzir o problema ou validar o fluxo e quais modos de falha precisam de teste. Resolva lacunas locais com a menor decisão coerente com os documentos e registre decisões de arquitetura relevantes.
5. Se faltar GPU, credencial de assinatura ou outro recurso externo, registre o impedimento específico na unidade afetada quando autorizado. Avance com simulação, documentação, integração e outras unidades liberadas. Não simule como concluída uma prova física.

## Forma de implementar

- Use Rust estável fixado, edição 2024, Cargo.lock versionado e target `x86_64-pc-windows-msvc`. A interface usa egui/eframe, a integração nativa usa windows-rs e o overlay é uma janela externa. PresentMon é auxiliar de captura versionado e opcional. Não introduza Electron, WebView, Node, Python de produção, dependência de RTSS ou serviço permanente para resolver uma tarefa local.
- Comece pelo contrato e por um teste que demonstre o resultado. Entregue uma fatia funcional com caminho de uso real. Evite crates vazios, mocks no fluxo de produção, telas estáticas e duplicação de abstrações.
- Mantenha o domínio livre de FFI e do relógio global. Use tipos para unidades e erros. Marque `unsafe` apenas nas fronteiras necessárias, com comentário `SAFETY` explicando invariantes. Teste ABI, ownership, drop, threading e falhas. Não retenha ponteiro além da vida útil do SDK.
- Chamadas de fornecedor nunca bloqueiam a interface ou o watchdog. Limite memória e filas, trate timeout, perda e encerramento. Uma amostra ausente ou vencida não vira zero.
- Nomeie identificadores de código em inglês. Documente decisões para colaboradores em português. Toda string de interface deve ser localizável em PT-BR e EN. Ofereça teclado, indicação textual de estado e alternativa a interações de arraste.
- Mantenha identidade visual, nomes e arquivos originais. Antes de incorporar dependência ou componente binário, conferir origem, licença da versão fixada e condições de redistribuição. Mantenha os avisos de terceiros.
- Vincule a mudança ao requisito Rxx, à seção Sx e à issue. Para novo comportamento ou nova capacidade, atualizar testes e documentos no mesmo PR.

## Limites de hardware e confiança

- **Padrão somente leitura.** Testes automatizados, CI comum e replay jamais exercem mutações reais. Não iniciar um ensaio físico por conta própria. Bancada exige operador presente, autorização explícita para a placa e ação e procedimento de recuperação revisado.
- Não escrever via BIOS, portas, registradores, drivers genéricos de acesso físico ou APIs privadas. Não remover proteções térmicas, elevar tensão, contornar limites ou tentar contornar anti-cheat. Nunca injetar código ou modificar outro processo para desenhar o overlay.
- Só o caminho guard → worker pode efetuar ajuste. Revalidar dispositivo, driver, época, exclusividade, faixa, unidade, passo, telemetria e recuperação. Mudança de identidade ou estado externo inesperado suspende a transação.
- Antes de qualquer alteração, preservar o estado anterior real e persistir o diário. Ler a configuração de volta. Confirmar em até 15 s ou iniciar reversão independente da UI. Restaurar todos os campos afetados ao fim da sessão. Se a recuperação ficar incerta, bloquear escritas, preservar o diário, mostrar pendência e começar em modo seguro.
- Salvar ou importar perfis não concede autorização. Nenhuma modificação física silenciosa no login, na troca de jogo ou após falha. Novos modelos, variantes, drivers e operações iniciam desabilitados até validação.
- Não incluir segredos, tokens, perfis pessoais, números de série, dumps de memória ou caminhos de usuário nas issues, commits, fotos e logs. Não baixar ou executar binários apontados por uma configuração do usuário. Relatos de segurança seguem [SECURITY.md](SECURITY.md).

## Verificação

No estado inicial os arquivos são de planejamento. B01 cria o workspace e a CI. Até existir `Cargo.toml`, não alegar que o projeto compila. Depois do bootstrap, executar a partir da raiz.

```powershell
rustc --version --verbose
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo test --workspace --locked
cargo build --workspace --release --locked --target x86_64-pc-windows-msvc
```

Na máquina Windows, executar também o binário de saída com `--version` e `--help`. A partir de B07, exercitar `doctor`, `monitor` e `replay`. Validar os conjuntos de features suportados e os caminhos com SDKs ausentes. Não ativar indiscriminadamente todas as features em uma máquina com placa real. Cross-compilation e CI verde não comprovam que o aplicativo funcionou no Windows ou na GPU.

| Mudança | Evidência mínima adicional |
| --- | --- |
| Domínio, perfis e métricas | Casos de referência e erros de fronteira, incluindo dados inválidos e versão de esquema desconhecida. |
| UI, bandeja ou overlay | Captura ou vídeo do fluxo real em Windows, teclado, foco, DPI e estado de falha. |
| Provedor | Contratos do simulador e execução no SO. Reivindicação de hardware requer relatório sanitizado de dispositivo físico. |
| Controle, IPC ou recuperação | Casos negativos, expiração, queda de processo e conflito. Para promover controle físico, incluir sequência de instalação, teste e restauração por operação. |
| Distribuição | Identidade do artefato, hash, integridade, teste em máquina limpa, atualização e retorno. |

## Conclusão e continuidade

- Prefira branch curta `feat/bNN-resumo` ou `fix/bNN-resumo` e PR revisável por unidade coerente. Use `Refs #N` enquanto faltar evidência. Use `Closes #N` somente quando todos os critérios daquela issue forem satisfeitos e sua integração puder encerrá-la.
- Distinguir **planejado**, **implementado**, **validado em simulação**, **validado no Windows**, **validado em hardware**, **não suportado na combinação testada** e **pendente**. Informe o que foi executado, o que falhou e o que ainda falta. Testes ignorados são pendências.
- Uma negativa de capacidade demonstrada pode fechar a investigação daquela função com UI bloqueada. Ela não comprova ajuste funcional. Mantenha o índice principal aberto até a entrega verificável da versão, conforme o PRD.
- Registre o SHA testado, ambiente, comandos, resultados, links e limitações. Se houver regressão, mantenha a issue aberta ou reabra com a evidência, respeitando as permissões recebidas.
- Se a missão dada for executar o roteiro inteiro, prossiga para a próxima issue disponível após cada validação. Não espere autorização para escolhas rotineiras já cobertas. Publicação de release, merge e outras ações externas dependem do escopo autorizado. Não trate um rascunho ou pacote local como release pública.
