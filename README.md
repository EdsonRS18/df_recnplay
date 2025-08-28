# 📊 Workshop: Visualização de Dados de Saúde - Como Enxergar o Além?

Este repositório contém o **dataset** utilizado no workshop *Visualização de Dados de Saúde: Como Enxergar o Além?*.  

---

## 📁 Estrutura do Dataset

O arquivo inclui informações relacionadas a casos notificados no sistema de saúde.  
Cada linha corresponde a uma notificação, e cada coluna descreve uma característica do caso.

### 📝 Dicionário de Dados

| Coluna       | Descrição |
|--------------|-----------|
| **DT_NOTIF** | Data da notificação do caso no sistema de saúde. |
| **ID_PACIE** | idade do paciente (anonimizado). |
| **SEXO**     | Sexo do paciente (`M` = Masculino, `F` = Feminino, `I` = Ignorado). |
| **COD_OCUP** | Código da principal atividade exercida pelo paciente nos últimos 15 dias. *(Ver categorias abaixo)* |
| **NIV_ESCO** | Nível de escolaridade do paciente. *(Ver categorias abaixo)* |
| **SEM_NOTIF** | Semana epidemiológica em que a notificação foi registrada (útil para análises temporais). |
| **UF_NOTIF** | Unidade Federativa (estado) onde o caso foi notificado. |
| **MUN_NOTIF** | Município onde o caso foi notificado. |
| **UF_RESID** | Unidade Federativa (estado) de residência do paciente. |
| **MUN_RESID** | Município de residência do paciente. |
| **UF_INFEF** | Unidade Federativa (estado) provável de infecção. |
| **MUN_INFEF** | Município provável de infecção. |

---
### 🔢 Categorias Detalhadas

#### `COD_OCUP` – Ocupação do paciente (últimos 15 dias)
- `1` = Agricultura  
- `2` = Pecuária  
- `3` = Doméstica  
- `4` = Turismo  
- `5` = Garimpagem  
- `6` = Exploração Vegetal  
- `7` = Caça / Pesca  
- `8` = Construção de Estradas e Barragens  
- `9` = Mineração  
- `10` = Viajante  
- `11` = Outros  
- `99` = Ignorado  

#### `NIV_ESCO` – Nível de escolaridade
- `0` = Analfabeto  
- `1` = 1ª a 4ª série incompleta do EF  
- `2` = 4ª série completa do EF  
- `3` = 5ª a 8ª série incompleta do EF  
- `4` = Ensino fundamental completo  
- `5` = Ensino médio incompleto  
- `6` = Ensino médio completo  
- `7` = Educação superior incompleto  
- `8` = Educação superior completo  
- `10` = Não se aplica  

---

📅 **Workshop realizado em:CARUARU [30/08/2025]
