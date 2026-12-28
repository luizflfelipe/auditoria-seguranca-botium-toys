# Auditoria de segurança: Botium Toys

Auditoria interna de segurança da Botium Toys, uma empresa fictícia de brinquedos com loja física e on-line. O projeto avalia os controles de segurança, verifica a conformidade com PCI DSS, GDPR e SOC, e recomenda o que implementar primeiro.

> Projeto desenvolvido como parte do **Certificado Profissional Google Cybersecurity**. A empresa e o cenário são fictícios e foram fornecidos pelo curso.

## Objetivo

Avaliar os ativos e os controles existentes para determinar o que precisa ser implementado para melhorar a postura de segurança da empresa.

**Escopo:** todo o programa de segurança da Botium Toys, incluindo ativos, dispositivos de funcionários, rede interna e sistemas.

## O que eu fiz

1. Analisei o relatório de escopo, metas e avaliação de riscos fornecido pelo curso.
2. Avaliei 14 controles administrativos, técnicos e físicos.
3. Avaliei 12 boas práticas de conformidade.
4. Priorizei as lacunas e escrevi recomendações para o gerente de TI.

## Resultados

A pontuação de risco informada no cenário é **8 em 10**.

| Avaliação | Atende | Não atende |
| --- | --- | --- |
| Controles de segurança | 7 | 7 |
| PCI DSS | 0 | 4 |
| GDPR | 3 | 1 |
| SOC tipo 1 e tipo 2 | 2 | 2 |

**Controles ausentes:** menor privilégio, plano de recuperação de desastres, segregação de funções, IDS, backups, criptografia e sistema de gerenciamento de senhas.

## Recomendações prioritárias

1. **Criptografia:** proteger os dados de cartão de crédito no armazenamento e na transmissão.
2. **Segregação de funções e menor privilégio:** limitar o acesso ao necessário para cada função.
3. **Backups:** criar cópias dos dados críticos e testar a restauração periodicamente.
4. **Plano de recuperação de desastres:** definir responsáveis, prioridades e prazos para retomar as operações.

A lista completa e as justificativas das recomendações estão em [checklist-controles-e-conformidade.pdf](checklist-controles-e-conformidade.pdf).

## Competências aplicadas

- Auditoria interna de segurança
- Avaliação de controles
- Análise de conformidade (PCI DSS, GDPR e SOC)
- Priorização de riscos
- Comunicação de recomendações

## Autor

**Luiz Felipe Fernandes Sergio**

## Créditos

Cenário e modelo da lista de verificação: Certificado Profissional Google Cybersecurity. As avaliações e recomendações são do autor.
