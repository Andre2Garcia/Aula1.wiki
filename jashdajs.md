# 🏛️ reservas@UÉvora (v1.0)
**Especificação do Sistema de Gestão de Reservas de Espaços e Equipamentos**

![Universidade de Évora](https://img.shields.io/badge/Institui%C3%A7%C3%A3o-Universidade%20de%20%C3%89vora-003366)
![UC](https://img.shields.io/badge/UC-Metodologias%20e%20Desenvolvimento%20de%20Software-blue)
![Estado](https://img.shields.io/badge/Fase-1%C2%AA%20Parte%20(Especifica%C3%A7%C3%A3o)-green)

---

## 📋 Identificação do Projeto

| Campo | Detalhe |
| :--- | :--- |
| **Unidade Curricular** | Metodologias e Desenvolvimento de Software (MDS) |
| **Docente** | Prof. Pedro Salgueiro (`pds@uevora.pt`) |
| **Instituição** | Universidade de Évora |
| **Repositório** | `TrabalhoFinalMDS` (Privado) |

### 👥 Equipa de Desenvolvimento
* **[Nome do Aluno 1]** – nº `[XXXXX]` (`@github-user-1`)
* **[Nome do Aluno 2]** – nº `[XXXXX]` (`@github-user-2`)
* **[Nome do Aluno 3]** – nº `[XXXXX]` (`@github-user-3`)

---

## 🎯 Visão Geral e Âmbito

O sistema **reservas@UÉvora** tem como objetivo modernizar a gestão de reservas de espaços físicos (salas de aula, laboratórios, auditórios, salas de estudo e salas de reuniões) e de equipamentos multimédia móveis da Universidade de Évora. 

Esta especificação define um *backend* robusto, consistente e auditável que substitui processos manuais informais (emails e folhas de cálculo), prevenindo sobreposições de horários (*double-booking*), automatizando fluxos de aprovação, controlando quotas e penalizações por não comparência (*No-Show*) e fornecendo métricas de ocupação.

---

## 👤 Atores do Sistema

| Ator | Tipo | Descrição / Responsabilidades Principais |
| :--- | :--- | :--- |
| **Utilizador Autenticado** | Base | Qualquer membro da comunidade académica com conta ativa; pesquisa espaços e consulta as suas reservas. |
| **Aluno** | Especialização | Reserva apenas espaços autorizados (ex.: salas de estudo) com limite máximo de 10 horas semanais. |
| **Docente** | Especialização | Aprovação automática em salas de reuniões e prioridade letiva sobre reservas comuns. |
| **Funcionário** | Especialização | Aprovação automática em salas de reuniões de trabalho. |
| **Gestor de Espaço** | Especializado | Gere espaços do departamento, aprova/rejeita pedidos, marca indisponibilidades e controla levantamentos/devoluções de equipamento. |
| **Administrador** | Sistema | Gere contas de gestores e associa-os aos respetivos departamentos/serviços. |
| **Serviço de Notificações / Horários** | Externo | Envio automático de emails (confirmações, cancelamentos, sanções) e sincronização de atividades letivas. |

---

## 🗺️ Índice da Documentação (Wiki)

Navegue pelas secções da especificação através dos links abaixo:

1. 📄 **[Decisões de Modelação e Relatório de Trabalho](1-Decisoes-de-Modelacao)** — *Justificação de decisões de engenharia e resolução de ambiguidades do enunciado.*
2. 📝 **[Requisitos de Utilizador (RU)](2-Requisitos-de-Utilizador)** — *Serviços e restrições do sistema em linguagem natural estruturada.*
3. ⚙️ **[Requisitos de Sistema (RS)](3-Requisitos-de-Sistema)** — *Requisitos Funcionais (RF) e Não-Funcionais (RNF) com critérios verificáveis.*
4. 📊 **[Diagrama de Casos de Uso (UML)](4-Diagrama-Casos-de-Uso)** — *Diagrama geral (Mermaid), fronteiras do sistema e relações entre atores.*
5. 📖 **[Descrição Textual dos Casos de Uso](5-Descricao-Casos-de-Uso)** — *Cenários Principais de Sucesso (MSS) e fluxos alternativos/extensões.*
6. 🏗️ **[Diagrama de Classes de Análise/Domínio (UML)](6-Diagrama-de-Classes)** — *Modelo conceptual com multiplicidades, atributos, operações e classes associativas.*