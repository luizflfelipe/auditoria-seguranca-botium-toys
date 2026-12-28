<div align="center">

# 🔐 Auditoria de segurança: Botium Toys

**Auditoria interna de segurança de uma empresa fictícia de brinquedos, com loja física e on-line**

![Google Cybersecurity](https://img.shields.io/badge/Google-Cybersecurity-4285F4?style=for-the-badge&logo=google&logoColor=white)
![PCI DSS](https://img.shields.io/badge/💳_PCI-DSS-00796B?style=for-the-badge)
![GDPR](https://img.shields.io/badge/🔏_GDPR-União_Europeia-003399?style=for-the-badge)
![SOC](https://img.shields.io/badge/📋_SOC-Tipo_1_e_2-6A1B9A?style=for-the-badge)

![Risco](https://img.shields.io/badge/risco-8_de_10-D32F2F?style=flat-square)
![Controles](https://img.shields.io/badge/controles-7_de_14-F57C00?style=flat-square)
![Status](https://img.shields.io/badge/status-concluído-2E7D32?style=flat-square)

[**📄 Ver a auditoria completa (PDF)**](checklist-controles-e-conformidade.pdf)

</div>

> [!NOTE]
> Projeto desenvolvido como parte do **Certificado Profissional Google Cybersecurity**. A empresa e o cenário são fictícios e foram fornecidos pelo curso.

---

## 🎯 Objetivo

Avaliar os ativos e os controles da Botium Toys para responder a uma pergunta: **o que precisa ser implementado primeiro para reduzir o risco da empresa?**

**Escopo:** todo o programa de segurança, incluindo ativos, dispositivos de funcionários, rede interna e sistemas.

## 🧭 Como a auditoria foi feita

```mermaid
flowchart LR
    A["📋 Escopo<br/>e metas"] --> B["⚠️ Análise<br/>dos riscos"]
    B --> C["🛡️ 14 controles<br/>avaliados"]
    C --> D["⚖️ 12 práticas de<br/>conformidade"]
    D --> E["✅ Recomendações<br/>priorizadas"]
```

## 📊 Resultados

| Avaliação | Atende | Situação |
| --- | :---: | --- |
| 🛡️ **Controles de segurança** | 7 de 14 | 🟩🟩🟩🟩🟩🟩🟩🟥🟥🟥🟥🟥🟥🟥 |
| 💳 **PCI DSS** | 0 de 4 | 🟥🟥🟥🟥 |
| 🔏 **GDPR** | 3 de 4 | 🟩🟩🟩🟥 |
| 📋 **SOC tipo 1 e tipo 2** | 2 de 4 | 🟩🟩🟥🟥 |

> [!WARNING]
> A empresa não atende a **nenhuma** das quatro boas práticas avaliadas do PCI DSS, e os dados de cartão dos clientes não são criptografados.

### 🛡️ Controles avaliados

| Controle | Categoria | Em vigor? |
| --- | --- | :---: |
| Menor privilégio | 👥 Administrativo | ❌ |
| Planos de recuperação de desastres | 👥 Administrativo | ❌ |
| Políticas de senha | 👥 Administrativo | ✅ |
| Segregação de funções | 👥 Administrativo | ❌ |
| Firewall | 💻 Técnico | ✅ |
| Sistema de detecção de intrusão (IDS) | 💻 Técnico | ❌ |
| Backups | 💻 Técnico | ❌ |
| Software antivírus | 💻 Técnico | ✅ |
| Monitoramento manual de sistemas legados | 💻 Técnico | ✅ |
| Criptografia | 💻 Técnico | ❌ |
| Sistema de gerenciamento de senhas | 💻 Técnico | ❌ |
| Fechaduras | 🏢 Físico | ✅ |
| Vigilância por CFTV | 🏢 Físico | ✅ |
| Detecção e prevenção de incêndios | 🏢 Físico | ✅ |

**O que os números mostram:** todos os controles físicos existem. As lacunas estão nos controles administrativos e técnicos, que protegem os dados e a continuidade do negócio.

<details>
<summary><b>⚖️ Ver as 12 boas práticas de conformidade</b></summary>

<br/>

**💳 PCI DSS: proteção de dados de cartão**

| Boa prática | Atende? |
| --- | :---: |
| Apenas usuários autorizados acessam dados de cartão | ❌ |
| Dados de cartão ficam em um ambiente seguro | ❌ |
| Criptografia nas transações de cartão | ❌ |
| Políticas seguras de gerenciamento de senhas | ❌ |

**🔏 GDPR: proteção de dados na União Europeia**

| Boa prática | Atende? |
| --- | :---: |
| Dados dos clientes da U.E. são privados e seguros | ❌ |
| Plano para notificar clientes da U.E. em até 72 horas | ✅ |
| Dados classificados e inventariados | ✅ |
| Políticas e processos de privacidade aplicados | ✅ |

**📋 SOC tipo 1 e tipo 2: controles da organização**

| Boa prática | Atende? |
| --- | :---: |
| Políticas de acesso de usuário estabelecidas | ❌ |
| Dados sensíveis (PII/SPII) são confidenciais | ❌ |
| Integridade dos dados | ✅ |
| Dados disponíveis para pessoas autorizadas | ✅ |

</details>

## 🚨 Recomendações prioritárias

| # | Recomendação | O que fazer | Risco que reduz |
| :---: | --- | --- | --- |
| **1** | 🔑 **Criptografia** | Proteger os dados de cartão no armazenamento e na transmissão | Exposição dos clientes e descumprimento do PCI DSS |
| **2** | 👤 **Segregação de funções e menor privilégio** | Limitar o acesso ao necessário para cada função | Vazamento e uso indevido de dados |
| **3** | 💾 **Backups** | Criar cópias dos dados críticos e testar a restauração | Perda permanente de dados |
| **4** | 🔄 **Plano de recuperação de desastres** | Definir responsáveis, prioridades e prazos | Demora para retomar as operações |

**Por que essa ordem?** Primeiro, o que expõe dados de clientes hoje. Depois, o que pode parar a empresa.

## 🧠 Competências aplicadas

![Auditoria](https://img.shields.io/badge/Auditoria_interna-263238?style=for-the-badge)
![Controles](https://img.shields.io/badge/Avaliação_de_controles-263238?style=for-the-badge)
![Conformidade](https://img.shields.io/badge/Conformidade-263238?style=for-the-badge)
![Riscos](https://img.shields.io/badge/Priorização_de_riscos-263238?style=for-the-badge)
![Comunicação](https://img.shields.io/badge/Recomendações_para_a_gestão-263238?style=for-the-badge)

---

<div align="center">

### 👨‍💻 Luiz Felipe Fernandes Sergio

Estudante de Segurança Cibernética na FIAP, com foco em GRC

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/luiz-felipe-fernandes-sergio/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/luizflfelipe)

<sub>Cenário e modelo da lista de verificação: Certificado Profissional Google Cybersecurity. As avaliações e recomendações são do autor.<br/>Os selos indicam os temas avaliados e não representam certificação nem vínculo com o Google ou com os órgãos citados.</sub>

</div>
