# Brasa · Roteiro de implementação

[Índice das issues](https://github.com/Personed/Brasa/issues/1) · [Marcos](https://github.com/Personed/Brasa/milestones) · [Requisitos](PRD.md) · [Arquitetura](SDD.md) · [Validação](docs/VALIDACAO.md)

Há **40 unidades de trabalho em seis marcos**. Cada unidade mantém seu código Bxx mesmo se o título mudar. Consulte a issue para saber o estado atual e as evidências. Este arquivo registra o escopo e as relações, sem duplicar o status.

## Como executar

Comece por [B01 · Workspace e CI](https://github.com/Personed/Brasa/issues/2). Após [B02](https://github.com/Personed/Brasa/issues/3), avance com o simulador e a descoberta de hardware em paralelo. Assim que houver fixtures, já é possível trabalhar na interface. A primeira entrega demonstrável é [B14](https://github.com/Personed/Brasa/issues/15). As mudanças no equipamento dependem de [B20](https://github.com/Personed/Brasa/issues/21) e do inventário da [RX 580](https://github.com/Personed/Brasa/issues/22).

- **P0** prioriza o caminho principal e a segurança. **P1** organiza as extensões e domínios que podem avançar depois da base. A coluna de dependências determina os pré-requisitos reais, inclusive quando um item P0 precisa do resultado de uma investigação P1.
- Os marcos agrupam resultados. Uma tarefa pronta pode começar antes do encerramento do marco anterior. Na falta de uma placa, registre o que está pendente e continue com os demais itens liberados.
- [B32](https://github.com/Personed/Brasa/issues/33) e [B33](https://github.com/Personed/Brasa/issues/34) são as duas investigações de escrita adicionais. Não bloqueiam a 1.0 focada em Polaris. Exigem prova antes de habilitar ou divulgar essas operações. Permanecem rastreáveis se a bancada estiver indisponível.
- Uma negativa comprovada pelo fornecedor pode concluir a investigação de uma operação, desde que a UI permaneça bloqueada e o motivo fique documentado. Ausência de teste é pendência. A versão com ajustes depende de alteração real reversível na placa de referência.

## Sequência técnica

```mermaid
flowchart TD
    A["B01–B02 · Base"] --> B["B03–B07 · Coleta e replay"]
    B --> C["B08–B14 · Versão de leitura"]
    B --> D["B15–B20 · Simulação de falhas"]
    B --> E["B21 · Inventário Polaris"]
    C --> F["B22–B27 · Ensaio Radeon"]
    D --> F
    E --> F
    C --> G["B28–B29 · Perfis"]
    D --> G
    B --> H["B30–B31 · Outros provedores"]
    H --> I["B32–B33 · Ensaios adicionais"]
    D --> I
    G --> J["B34–B39 · Validação da versão"]
    F --> J
    H --> J
    J --> K["B40 · Publicação verificada"]
```

O diagrama resume frentes de trabalho. As tabelas indicam as dependências exatas. **CI** exige teste repetível. **Windows** requer execução no sistema-alvo. **Bancada** exige hardware real. **Entrega** exige artefato e procedimento reproduzível.

## [M1 · Base e telemetria](https://github.com/Personed/Brasa/milestone/1)

Entregar um coletor Rust para Windows x64 com replay determinístico, identificação de GPUs e leitura de sensores. Nenhum caminho de escrita habilitado.

| Trabalho | Prioridade | Depende de | Evidência |
| --- | --- | --- | --- |
| [B01 · Criar o workspace Cargo e a CI para Windows x64](https://github.com/Personed/Brasa/issues/2) | P0 | Pode começar | Windows |
| [B02 · Modelar adaptadores, capacidades e amostras tipadas](https://github.com/Personed/Brasa/issues/3) | P0 | [#2](https://github.com/Personed/Brasa/issues/2) | CI |
| [B03 · Construir simulador e reprodução determinística de sessões](https://github.com/Personed/Brasa/issues/4) | P0 | [#3](https://github.com/Personed/Brasa/issues/3) | CI |
| [B04 · Enumerar GPUs por DXGI e reconciliar a identidade do dispositivo](https://github.com/Personed/Brasa/issues/5) | P0 | [#3](https://github.com/Personed/Brasa/issues/3) | Windows |
| [B05 · Coletar CPU, RAM, memória gráfica e carga no Windows](https://github.com/Personed/Brasa/issues/6) | P0 | [#4](https://github.com/Personed/Brasa/issues/4), [#5](https://github.com/Personed/Brasa/issues/5) | Windows |
| [B06 · Integrar telemetria Radeon com ADLX e avaliar ADL legado](https://github.com/Personed/Brasa/issues/7) | P0 | [#4](https://github.com/Personed/Brasa/issues/4), [#5](https://github.com/Personed/Brasa/issues/5) | Windows |
| [B07 · Entregar o coletor integrado com CLI e exportação local](https://github.com/Personed/Brasa/issues/8) | P0 | [#6](https://github.com/Personed/Brasa/issues/6), [#7](https://github.com/Personed/Brasa/issues/7) | Windows |

## [M2 · Painel, overlay e benchmarks](https://github.com/Personed/Brasa/milestone/2)

Entregar o primeiro aplicativo utilizável em modo de leitura. Medir FPS e tempos de quadro, exibir métricas em jogo e comparar sessões locais sem depender do RTSS.

| Trabalho | Prioridade | Depende de | Evidência |
| --- | --- | --- | --- |
| [B08 · Construir a janela principal, a bandeja e a navegação acessível](https://github.com/Personed/Brasa/issues/9) | P0 | [#4](https://github.com/Personed/Brasa/issues/4), [#5](https://github.com/Personed/Brasa/issues/5) | Windows |
| [B09 · Exibir sensores ao vivo, históricos e alertas térmicos](https://github.com/Personed/Brasa/issues/10) | P0 | [#8](https://github.com/Personed/Brasa/issues/8), [#9](https://github.com/Personed/Brasa/issues/9) | Windows |
| [B10 · Capturar eventos de apresentação por jogo com PresentMon](https://github.com/Personed/Brasa/issues/11) | P0 | [#4](https://github.com/Personed/Brasa/issues/4), [#5](https://github.com/Personed/Brasa/issues/5) | Windows |
| [B11 · Calcular FPS, 1% low e percentis de tempo de quadro](https://github.com/Personed/Brasa/issues/12) | P0 | [#11](https://github.com/Personed/Brasa/issues/11) | CI |
| [B12 · Renderizar o overlay externo com Win32 e Direct2D](https://github.com/Personed/Brasa/issues/13) | P0 | [#10](https://github.com/Personed/Brasa/issues/10), [#12](https://github.com/Personed/Brasa/issues/12) | Windows |
| [B13 · Gravar, comparar e exportar sessões de benchmark](https://github.com/Personed/Brasa/issues/14) | P0 | [#10](https://github.com/Personed/Brasa/issues/10), [#12](https://github.com/Personed/Brasa/issues/12) | Windows |
| [B14 · Validar a primeira versão somente leitura de ponta a ponta](https://github.com/Personed/Brasa/issues/15) | P0 | [#13](https://github.com/Personed/Brasa/issues/13), [#14](https://github.com/Personed/Brasa/issues/14) | Windows |

## [M3 · Ajustes reversíveis](https://github.com/Personed/Brasa/milestone/3)

Validar em simulação as capacidades por adaptador, confirmação, supervisão, restauração, falhas e modo seguro antes de liberar qualquer mudança física.

| Trabalho | Prioridade | Depende de | Evidência |
| --- | --- | --- | --- |
| [B15 · Definir a política de autorização de cada controle](https://github.com/Personed/Brasa/issues/16) | P0 | [#3](https://github.com/Personed/Brasa/issues/3), [#4](https://github.com/Personed/Brasa/issues/4) | CI |
| [B16 · Isolar o processo de controle e restringir a comunicação local](https://github.com/Personed/Brasa/issues/17) | P0 | [#5](https://github.com/Personed/Brasa/issues/5), [#16](https://github.com/Personed/Brasa/issues/16) | Windows |
| [B17 · Implementar transações com prévia, releitura e prazo para confirmar](https://github.com/Personed/Brasa/issues/18) | P0 | [#16](https://github.com/Personed/Brasa/issues/16), [#17](https://github.com/Personed/Brasa/issues/17) | CI |
| [B18 · Supervisionar falhas, restaurar a sessão e recuperar na inicialização](https://github.com/Personed/Brasa/issues/19) | P0 | [#18](https://github.com/Personed/Brasa/issues/18) | Windows |
| [B19 · Criar editores de ajustes com comparação e reversão visível](https://github.com/Personed/Brasa/issues/20) | P0 | [#9](https://github.com/Personed/Brasa/issues/9), [#18](https://github.com/Personed/Brasa/issues/18), [#19](https://github.com/Personed/Brasa/issues/19) | Windows |
| [B20 · Executar a matriz de falhas antes de ativar a bancada](https://github.com/Personed/Brasa/issues/21) | P0 | [#19](https://github.com/Personed/Brasa/issues/19), [#20](https://github.com/Personed/Brasa/issues/20) | Windows |

## [M4 · Radeon e validação Polaris](https://github.com/Personed/Brasa/milestone/4)

Validar na RX 580 os controles que o driver realmente disponibilizar, incluindo ventoinhas, potência, clocks e tensão. Publicar evidências por operação e limites observados.

| Trabalho | Prioridade | Depende de | Evidência |
| --- | --- | --- | --- |
| [B21 · Mapear capacidades e sensores da RX 580 física sem alterar a placa](https://github.com/Personed/Brasa/issues/22) | P0 | [#7](https://github.com/Personed/Brasa/issues/7), [#8](https://github.com/Personed/Brasa/issues/8) | Bancada |
| [B22 · Conectar o worker Radeon à política de bancada](https://github.com/Personed/Brasa/issues/23) | P0 | [#15](https://github.com/Personed/Brasa/issues/15), [#21](https://github.com/Personed/Brasa/issues/21), [#22](https://github.com/Personed/Brasa/issues/22) | Bancada |
| [B23 · Controlar o limite de potência sem confundir watts e porcentagem](https://github.com/Personed/Brasa/issues/24) | P0 | [#23](https://github.com/Personed/Brasa/issues/23) | Bancada |
| [B24 · Aplicar curvas de ventoinha delegadas ao controlador da GPU](https://github.com/Personed/Brasa/issues/25) | P0 | [#23](https://github.com/Personed/Brasa/issues/23) | Bancada |
| [B25 · Ajustar separadamente frequências do núcleo e da VRAM](https://github.com/Personed/Brasa/issues/26) | P0 | [#23](https://github.com/Personed/Brasa/issues/23) | Bancada |
| [B26 · Implementar undervolt apenas com semântica de tensão verificável](https://github.com/Personed/Brasa/issues/27) | P1 | [#23](https://github.com/Personed/Brasa/issues/23), [#26](https://github.com/Personed/Brasa/issues/26) | Bancada |
| [B27 · Certificar a matriz Polaris e habilitar somente operações comprovadas](https://github.com/Personed/Brasa/issues/28) | P0 | [#24](https://github.com/Personed/Brasa/issues/24), [#25](https://github.com/Personed/Brasa/issues/25), [#26](https://github.com/Personed/Brasa/issues/26), [#27](https://github.com/Personed/Brasa/issues/27) | Bancada |

## [M5 · Perfis e cobertura de GPUs](https://github.com/Personed/Brasa/milestone/5)

Entregar perfis por aplicativo, atalhos, monitoramento NVIDIA e Intel e matriz de suporte por dispositivo. Ampliar ajustes somente onde houver suporte documentado e recuperação comprovada.

| Trabalho | Prioridade | Depende de | Evidência |
| --- | --- | --- | --- |
| [B28 · Salvar e importar perfis locais vinculados ao adaptador](https://github.com/Personed/Brasa/issues/29) | P0 | [#10](https://github.com/Personed/Brasa/issues/10), [#20](https://github.com/Personed/Brasa/issues/20) | Windows |
| [B29 · Ativar perfis por jogo e atalhos sem reaplicar ajustes às cegas](https://github.com/Personed/Brasa/issues/30) | P1 | [#13](https://github.com/Personed/Brasa/issues/13), [#19](https://github.com/Personed/Brasa/issues/19), [#29](https://github.com/Personed/Brasa/issues/29) | Windows |
| [B30 · Integrar sensores NVIDIA por NVML e avaliar NVAPI pública](https://github.com/Personed/Brasa/issues/31) | P1 | [#5](https://github.com/Personed/Brasa/issues/5), [#8](https://github.com/Personed/Brasa/issues/8) | Windows |
| [B31 · Integrar telemetria Intel por IGCL e distinguir memória compartilhada](https://github.com/Personed/Brasa/issues/32) | P1 | [#5](https://github.com/Personed/Brasa/issues/5), [#8](https://github.com/Personed/Brasa/issues/8) | Windows |
| [B32 · Verificar controles reversíveis em uma GeForce de referência](https://github.com/Personed/Brasa/issues/33) | P1 | [#21](https://github.com/Personed/Brasa/issues/21), [#31](https://github.com/Personed/Brasa/issues/31) | Bancada |
| [B33 · Validar controles documentados em Intel Arc de referência](https://github.com/Personed/Brasa/issues/34) | P1 | [#21](https://github.com/Personed/Brasa/issues/21), [#32](https://github.com/Personed/Brasa/issues/32) | Bancada |

## [M6 · Qualidade e versão 1.0](https://github.com/Personed/Brasa/milestone/6)

Concluir testes de ponta a ponta no Windows, medir impacto, validar instalação e atualização, auditar dependências e publicar artefatos verificáveis com matriz de compatibilidade.

| Trabalho | Prioridade | Depende de | Evidência |
| --- | --- | --- | --- |
| [B34 · Auditar dependências, privacidade e limites de privilégio](https://github.com/Personed/Brasa/issues/35) | P0 | [#11](https://github.com/Personed/Brasa/issues/11), [#17](https://github.com/Personed/Brasa/issues/17), [#29](https://github.com/Personed/Brasa/issues/29) | Windows |
| [B35 · Medir impacto no jogo, memória, CPU e estabilidade prolongada](https://github.com/Personed/Brasa/issues/36) | P0 | [#15](https://github.com/Personed/Brasa/issues/15), [#28](https://github.com/Personed/Brasa/issues/28), [#30](https://github.com/Personed/Brasa/issues/30) | Bancada |
| [B36 · Gerar instalador por usuário e pacote portátil para Windows x64](https://github.com/Personed/Brasa/issues/37) | P0 | [#15](https://github.com/Personed/Brasa/issues/15), [#35](https://github.com/Personed/Brasa/issues/35) | Entrega |
| [B37 · Verificar atualizações assinadas e recuperar a versão anterior](https://github.com/Personed/Brasa/issues/38) | P0 | [#19](https://github.com/Personed/Brasa/issues/19), [#37](https://github.com/Personed/Brasa/issues/37) | Entrega |
| [B38 · Executar os fluxos E2E no Windows com o pacote distribuível](https://github.com/Personed/Brasa/issues/39) | P0 | [#28](https://github.com/Personed/Brasa/issues/28), [#30](https://github.com/Personed/Brasa/issues/30), [#31](https://github.com/Personed/Brasa/issues/31), [#32](https://github.com/Personed/Brasa/issues/32), [#37](https://github.com/Personed/Brasa/issues/37), [#38](https://github.com/Personed/Brasa/issues/38) | Bancada |
| [B39 · Documentar instalação, compatibilidade e recuperação para usuários](https://github.com/Personed/Brasa/issues/40) | P0 | [#28](https://github.com/Personed/Brasa/issues/28), [#30](https://github.com/Personed/Brasa/issues/30), [#35](https://github.com/Personed/Brasa/issues/35), [#37](https://github.com/Personed/Brasa/issues/37) | Entrega |
| [B40 · Validar o candidato e publicar o Brasa 1.0 no GitHub Releases](https://github.com/Personed/Brasa/issues/41) | P0 | [#36](https://github.com/Personed/Brasa/issues/36), [#38](https://github.com/Personed/Brasa/issues/38), [#39](https://github.com/Personed/Brasa/issues/39), [#40](https://github.com/Personed/Brasa/issues/40) | Entrega |

## Cobertura dos requisitos

| ID | Resultado | Issues associadas |
| --- | --- | --- |
| R01 | Aplicação e ciclo de vida | [#2](https://github.com/Personed/Brasa/issues/2), [#8](https://github.com/Personed/Brasa/issues/8), [#9](https://github.com/Personed/Brasa/issues/9), [#15](https://github.com/Personed/Brasa/issues/15), [#37](https://github.com/Personed/Brasa/issues/37) |
| R02 | Identificação de GPU | [#3](https://github.com/Personed/Brasa/issues/3), [#5](https://github.com/Personed/Brasa/issues/5), [#7](https://github.com/Personed/Brasa/issues/7), [#22](https://github.com/Personed/Brasa/issues/22), [#31](https://github.com/Personed/Brasa/issues/31), [#32](https://github.com/Personed/Brasa/issues/32) |
| R03 | Telemetria | [#3](https://github.com/Personed/Brasa/issues/3), [#4](https://github.com/Personed/Brasa/issues/4), [#6](https://github.com/Personed/Brasa/issues/6), [#7](https://github.com/Personed/Brasa/issues/7), [#8](https://github.com/Personed/Brasa/issues/8), [#10](https://github.com/Personed/Brasa/issues/10), [#22](https://github.com/Personed/Brasa/issues/22), [#31](https://github.com/Personed/Brasa/issues/31), [#32](https://github.com/Personed/Brasa/issues/32) |
| R04 | Histórico e dados locais | [#8](https://github.com/Personed/Brasa/issues/8), [#10](https://github.com/Personed/Brasa/issues/10), [#14](https://github.com/Personed/Brasa/issues/14), [#29](https://github.com/Personed/Brasa/issues/29), [#35](https://github.com/Personed/Brasa/issues/35) |
| R05 | Interface e acessibilidade | [#9](https://github.com/Personed/Brasa/issues/9), [#10](https://github.com/Personed/Brasa/issues/10), [#13](https://github.com/Personed/Brasa/issues/13), [#15](https://github.com/Personed/Brasa/issues/15), [#20](https://github.com/Personed/Brasa/issues/20), [#39](https://github.com/Personed/Brasa/issues/39), [#40](https://github.com/Personed/Brasa/issues/40) |
| R06 | Captura de quadros | [#11](https://github.com/Personed/Brasa/issues/11), [#15](https://github.com/Personed/Brasa/issues/15) |
| R07 | Estatísticas | [#12](https://github.com/Personed/Brasa/issues/12), [#14](https://github.com/Personed/Brasa/issues/14) |
| R08 | Overlay | [#13](https://github.com/Personed/Brasa/issues/13), [#15](https://github.com/Personed/Brasa/issues/15), [#39](https://github.com/Personed/Brasa/issues/39) |
| R09 | Comparação de sessões | [#14](https://github.com/Personed/Brasa/issues/14), [#15](https://github.com/Personed/Brasa/issues/15), [#39](https://github.com/Personed/Brasa/issues/39) |
| R10 | Autorização dos ajustes | [#16](https://github.com/Personed/Brasa/issues/16), [#17](https://github.com/Personed/Brasa/issues/17), [#18](https://github.com/Personed/Brasa/issues/18), [#20](https://github.com/Personed/Brasa/issues/20), [#21](https://github.com/Personed/Brasa/issues/21), [#22](https://github.com/Personed/Brasa/issues/22), [#23](https://github.com/Personed/Brasa/issues/23), [#24](https://github.com/Personed/Brasa/issues/24), [#25](https://github.com/Personed/Brasa/issues/25), [#26](https://github.com/Personed/Brasa/issues/26), [#27](https://github.com/Personed/Brasa/issues/27), [#28](https://github.com/Personed/Brasa/issues/28), [#33](https://github.com/Personed/Brasa/issues/33), [#34](https://github.com/Personed/Brasa/issues/34) |
| R11 | Recuperação | [#4](https://github.com/Personed/Brasa/issues/4), [#17](https://github.com/Personed/Brasa/issues/17), [#18](https://github.com/Personed/Brasa/issues/18), [#19](https://github.com/Personed/Brasa/issues/19), [#20](https://github.com/Personed/Brasa/issues/20), [#21](https://github.com/Personed/Brasa/issues/21), [#23](https://github.com/Personed/Brasa/issues/23), [#24](https://github.com/Personed/Brasa/issues/24), [#25](https://github.com/Personed/Brasa/issues/25), [#26](https://github.com/Personed/Brasa/issues/26), [#27](https://github.com/Personed/Brasa/issues/27), [#28](https://github.com/Personed/Brasa/issues/28), [#30](https://github.com/Personed/Brasa/issues/30), [#33](https://github.com/Personed/Brasa/issues/33), [#34](https://github.com/Personed/Brasa/issues/34), [#38](https://github.com/Personed/Brasa/issues/38), [#39](https://github.com/Personed/Brasa/issues/39) |
| R12 | Ventilação | [#20](https://github.com/Personed/Brasa/issues/20), [#25](https://github.com/Personed/Brasa/issues/25), [#28](https://github.com/Personed/Brasa/issues/28) |
| R13 | Energia, clocks e tensão | [#20](https://github.com/Personed/Brasa/issues/20), [#24](https://github.com/Personed/Brasa/issues/24), [#26](https://github.com/Personed/Brasa/issues/26), [#27](https://github.com/Personed/Brasa/issues/27), [#28](https://github.com/Personed/Brasa/issues/28) |
| R14 | Perfis | [#29](https://github.com/Personed/Brasa/issues/29), [#30](https://github.com/Personed/Brasa/issues/30), [#39](https://github.com/Personed/Brasa/issues/39) |
| R15 | Cobertura de hardware | [#28](https://github.com/Personed/Brasa/issues/28), [#31](https://github.com/Personed/Brasa/issues/31), [#32](https://github.com/Personed/Brasa/issues/32), [#33](https://github.com/Personed/Brasa/issues/33), [#34](https://github.com/Personed/Brasa/issues/34), [#39](https://github.com/Personed/Brasa/issues/39), [#40](https://github.com/Personed/Brasa/issues/40) |
| R16 | Desempenho | [#36](https://github.com/Personed/Brasa/issues/36), [#41](https://github.com/Personed/Brasa/issues/41) |
| R17 | Distribuição | [#37](https://github.com/Personed/Brasa/issues/37), [#38](https://github.com/Personed/Brasa/issues/38), [#39](https://github.com/Personed/Brasa/issues/39), [#40](https://github.com/Personed/Brasa/issues/40), [#41](https://github.com/Personed/Brasa/issues/41) |
| R18 | Privacidade e procedência | [#35](https://github.com/Personed/Brasa/issues/35), [#37](https://github.com/Personed/Brasa/issues/37), [#38](https://github.com/Personed/Brasa/issues/38), [#40](https://github.com/Personed/Brasa/issues/40), [#41](https://github.com/Personed/Brasa/issues/41) |
