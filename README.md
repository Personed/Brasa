# Brasa

**Monitoramento e ajustes de GPU para Windows, em Rust.** O Brasa é um projeto independente de código aberto para acompanhar o desempenho de jogos, comparar sessões e testar configurações de placa de vídeo com reversão verificável.

> [!NOTE]
> O projeto está em planejamento. Ainda não há binário, workspace Cargo ou suporte físico validado. A primeira placa de referência será a Radeon RX 580 de 8 GB.

[Começar pela primeira issue](https://github.com/Personed/Brasa/issues/2) · [Acompanhar o projeto](https://github.com/Personed/Brasa/issues/1) · [Ver os seis marcos](https://github.com/Personed/Brasa/milestones)

## O que queremos construir

- **Painel local** com sensores de GPU, CPU e memória, históricos, alertas e identificação clara de leituras ausentes.
- **Overlay externo** para janela e tela sem bordas, com FPS, tempo de quadro e métricas escolhidas pelo usuário. Captura opcional pelo PresentMon, sem dependência do RTSS.
- **Benchmarks A/B** com FPS médio, 1% low, percentis de tempo de quadro e dados exportáveis.
- **Ajustes com prévia e reversão** para potência, ventoinhas, frequência do núcleo, VRAM e undervolt, conforme o suporte comprovado de cada placa e driver.
- **Perfis por jogo** com configurações visuais automáticas e autorização local para mudanças físicas.

A primeira entrega funciona em leitura. Se a fonte de quadros ou um sensor não estiver disponível, os demais recursos devem continuar funcionando. O projeto contempla outros provedores para GeForce e Intel, com evidência separada por operação.

## Documentação

| Para entender | Arquivo |
| --- | --- |
| O que será entregue e como medir o resultado | [PRD.md](PRD.md) |
| Arquitetura Rust, APIs do Windows, captura e recuperação | [SDD.md](SDD.md) |
| Dependências das 40 tarefas e cobertura dos requisitos | [ROADMAP.md](ROADMAP.md) |
| Como contribuir e qual evidência anexar ao PR | [AGENTS.md](AGENTS.md) |
| O que foi verificado em cada placa e driver | [COMPATIBILIDADE.md](docs/COMPATIBILIDADE.md) |
| Como testar, reproduzir falhas e medir impacto no jogo | [VALIDACAO.md](docs/VALIDACAO.md) |
| Como relatar um problema de segurança | [SECURITY.md](SECURITY.md) |

## Primeira contribuição

A [B01](https://github.com/Personed/Brasa/issues/2) cria o workspace e a CI para Windows x64. Depois dos contratos de domínio, o [simulador](https://github.com/Personed/Brasa/issues/4) e a [descoberta de adaptadores](https://github.com/Personed/Brasa/issues/5) podem avançar em paralelo. O [primeiro candidato](https://github.com/Personed/Brasa/issues/15) deve permitir comparar duas sessões sem alterar a placa.

## Licença

[MIT](LICENSE) para o trabalho original do Brasa. SDKs, drivers e componentes de terceiros conservam suas próprias licenças. O projeto não tem vínculo com os fabricantes de hardware.
