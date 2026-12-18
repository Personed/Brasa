# Segurança do Brasa

O projeto está em planejamento e ainda não distribui versões oficiais. Não há binário que possa ser apresentado como release do projeto neste momento.

## Comunicação privada

Se a aba **Security** do repositório oferecer **Report a vulnerability**, use esse canal privado. Se ele estiver indisponível, solicite ao mantenedor um canal privado sem expor o defeito. Evite publicar detalhes sensíveis, segredos ou dumps em issues e PRs.

Inclua versão ou commit, Windows e driver, comportamento observado, impacto, pré-condições e uma reprodução mínima sanitizada. Quando possível, use um provedor simulado. Não provoque superaquecimento, dano físico ou perda de dados para comprovar uma falha.

## Falhas que afetam o hardware

Uma alteração sem consentimento, ajuste aplicado à placa errada, falha de restauração, diário inválido, volta automática de perfil após falha ou atualização sem verificação deve receber prioridade de segurança. Suspender a operação afetada, preservar a identificação do build e investigar com testes simulados. Não promover a próxima versão com o controle afetado ativo sem nova validação.

Em equipamento real com estado incerto, interrompa novos testes e cargas de trabalho, consulte o procedimento oficial de recuperação do fabricante e confirme a configuração efetiva antes de continuar. Não anexe identificadores pessoais do equipamento ou o diário bruto.

O [protocolo de bancada](docs/VALIDACAO.md) e o [projeto técnico](SDD.md#s9) descrevem os resultados que precisam ser verificados.
