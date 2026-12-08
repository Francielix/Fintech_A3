# Fintech_A3 : Auditoria Forense de Transações

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-NumPy-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

**FinTech Analytics (EQ03)**

Matemática Computacional Aplicada, UniFG, Prof. Ciro Chaves.

Uma fintech fictícia, três tabelas e uma pergunta: **onde estão os sinais de fraude?** Este projeto responde usando operações com bits, teoria de conjuntos, joins, combinatória, estatística e teoria dos grafos, tudo com Pandas e NumPy, sem `for` sobre linhas.

## Equipe EQ03

| Nome | RA | Curso |
|------|----|-------|
| Fernando Rebouças Aguiar | 1012621005 | ADS |
| Flávia Silva de Lima | 1012618819 | ADS |
| Flávio Eliel Pinto Lima | 1012613631 | CCP |
| Franciele Couto Costa Souza | 1012615372 | ADS |

Semente da equipe (soma dos RAs): **4050468827**  
Byte de configuração: 4050468827 mod 256 = 219 = `0xDB`. Nibble de conformidade: `0x0B` (11).


## Pipeline de análise

O projeto foi dividido em quatro etapas de análise, utilizando três arquivos CSV como base para o processamento dos dados e a investigação de possíveis padrões suspeitos nas transações financeiras.

```mermaid
flowchart TD
    A["3 arquivos CSV"] --> B["Etapa 1<br/>Bits e conjuntos"]
    A --> C["Etapa 2<br/>Joins e conjuntos de contas"]
    A --> D["Etapa 3<br/>Combinatória e estatística"]
    A --> E["Etapa 4<br/>Matriz de adjacência e grafo"]
    E --> F["grafo_fraude_etapa4.png"]
```

### Etapas do processamento

- **Etapa 1 – Bits e conjuntos:** aplicação de operações bitwise e conceitos de conjuntos.
- **Etapa 2 – Joins e conjuntos de contas:** integração dos dados e análise das relações entre as contas.
- **Etapa 3 – Combinatória e estatística:** aplicação de conceitos matemáticos e estatísticos para análise das transações.
- **Etapa 4 – Matriz de adjacência e grafo:** representação das relações entre os elementos por meio de grafos, com geração da imagem `grafo_fraude_etapa4.png`.


## Estrutura do repositório

```text
Fintech_A3/
├── README.md
├── requirements.txt
├── gerador_fintech.py
├── .gitignore
├── data/
│   ├── contas_clientes.csv
│   ├── dispositivos_autenticados.csv
│   └── transacoes_financeiras.csv
├── notebooks/
│   └── projeto_a3_fintech.ipynb
└── images/
    └── grafo_fraude_etapa4.png
```

## Dicionário de dados (colunas usadas no projeto)

| Arquivo | Coluna | O que representa |
|---------|--------|------------------|
| `contas_clientes.csv` | `id_conta` | Identificador da conta cadastrada |
| | `tipo_conta` | Perfil da conta (ex.: PF_Varejo) |
| | `regiao` | Região da conta |
| | `limite_operacional` | Limite de valor por transação |
| `dispositivos_autenticados.csv` | `id_device` | Identificador do dispositivo |
| | `id_conta` | Conta associada ao dispositivo |
| | `flag_seguranca_hex` | Flag de segurança em hexadecimal (ex.: `0xDB`) |
| `transacoes_financeiras.csv` | `id_conta_origem` / `id_conta_destino` | Quem enviou e quem recebeu |
| | `valor` | Valor da transferência (R$) |
| | `faixa_horaria` | Período do dia (ex.: Madrugada) |
| | `alerta_fraude` | 1 se a transação gerou alerta, 0 se não |
| | `id_device` | Dispositivo usado na transação |

---

## Tecnologias

- Python
- Pandas e NumPy (operações vetorizadas)
- NetworkX e Matplotlib (grafo da Etapa 4)
- Jupyter Notebook

## Como executar

```bash
git clone https://github.com/Francielix/Fintech_A3.git
cd Fintech_A3
pip install -r requirements.txt
jupyter notebook notebooks/projeto_a3_fintech.ipynb
```

O notebook lê os CSVs de `../data/` e salva o grafo em `../images/`, então ele deve ser aberto de dentro da pasta `notebooks/`.

## O que foi feito

### Etapa 1 – Bits e conjuntos

Cada dispositivo tem uma flag de segurança em hexadecimal. Só os 4 bits de baixo (o *nibble*) importam para a conformidade. Para checar, isolamos esses bits com `AND 0x0F` e comparamos com `0x0B` usando `XOR`: se o resultado é 0, os bits são idênticos.

**Exemplo** (valores ilustrativos):

| Flag | `AND 0x0F` | `XOR 0x0B` | Resultado |
|------|-----------|-----------|-----------|
| `0xDB` | `0x0B` | `0x00` | ✅ Íntegro |
| `0xA7` | `0x07` | `0x0C` | ❌ Acesso violado |

**Resultado:**
- ✅ **5** acessos íntegros
- ❌ **90** acessos violados
- Dispositivos usados por mais de uma conta: **nenhum** no arquivo `dispositivos_autenticados.csv` (cada `id_device` aparece uma única vez) e **95 de 95** no log transacional (`transacoes_financeiras.csv`), onde cada aparelho aparece ligado a várias contas de origem

**Como interpretar:** quase todos os acessos (90 de 95) fogem do padrão de conformidade da equipe, o que torna o conjunto de dispositivos pouco confiável como fonte de autenticação.

### Etapa 2: Joins

Juntamos as transações com o cadastro de duas formas:

| Tipo de join | Linhas |
|--------------|--------|
| INNER JOIN | 1456 |
| LEFT JOIN | 1500 |

As **44 linhas** de diferença são transferências de **7 contas que não existem no cadastro** (`CTA_8801` a `CTA_8807`), num total de **R$ 93.307,57**.

Comparação entre contas cadastradas e contas que enviaram transações:

| Conjunto | Quantidade |
|----------|-----------|
| Contas cadastradas | 120 |
| Contas que enviaram transações | 107 |
| Ociosas (cadastradas, sem transação) | 20 |
| Clandestinas (transação, sem cadastro) | 7 |
| Diferença simétrica | 27 |
| União | 127 |
| Interseção | 100 |

A diferença simétrica confere com a união menos a interseção (127 − 100 = 27).

### Etapa 3: Combinatória e estatística

- Multiplicando tipos de conta, regiões, faixas de horário e estar ou não acima do limite, chegamos a **96 perfis possíveis**. Destes, **33 não aparecem** nos dados.
- Na probabilidade condicional de alerta, o maior valor foi **Madrugada com PF_Varejo (54,55%)**.
- Na comparação entre média e mediana por região, o **Centro-Oeste** tem a maior diferença (**R$ 2.065,41**).

**Como interpretar:** quando a média fica bem acima da mediana, poucas transações muito altas estão puxando a média para cima. É exatamente o tipo de comportamento que merece atenção numa auditoria.

### Etapa 4: Grafo

Montamos a matriz de adjacência das contas `CTA_1000` a `CTA_1009` e procuramos três padrões suspeitos:

| Padrão | Contas envolvidas |
|--------|-------------------|
| Auto-transferência (diagonal da matriz) | `CTA_1001` |
| Transferências nos dois sentidos | `CTA_1000` ↔ `CTA_1002` e `CTA_1003` ↔ `CTA_1004` |
| Triângulo (ciclo) | `CTA_1005` → `CTA_1006` → `CTA_1007` → `CTA_1005` |

**Legenda das cores do grafo:**

| Cor | Significado |
|-----|-------------|
| 🔴 Vermelho | Faz parte de um triângulo (A→B→C→A) |
| 🟠 Laranja | Transfere nos dois sentidos com outra conta (A↔B) |
| 🟣 Roxo | Auto-transferência (A→A) |
| 🔵 Azul claro | Sem padrão suspeito |

![Grafo de fraude, Etapa 4](images/grafo_fraude_etapa4.png)

**Nota sobre nomes de arquivos, colunas e métricas:** 
Os arquivos e colunas seguem exatamente a estrutura gerada pela base da equipe, com algumas diferenças de nomenclatura em relação ao guia: dispositivos_autenticados.csv e id_device (equivalentes a sessoes_dispositivos.csv e id_dispositivo), limite_operacional (equivalente a limite_diario), PF_Varejo, PF_Prime, PJ_MEI e PJ_Corporate em tipo_conta, id_conta_origem e id_conta_destino para origem e destino das transações, e alerta_fraude (equivalente a alerta_sistema). 

A métrica codd_retro_idx não vem pronta no gerador e foi calculada no notebook pela dispersão relativa ((Média - Mediana) / Mediana) * 100.

## Contexto acadêmico

Trabalho desenvolvido na disciplina de **Matemática Computacional Aplicada**, no Centro Universitário UniFG, sob orientação do **Prof. Ciro Chaves**.
