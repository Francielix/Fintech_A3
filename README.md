# Fintech_A3

FinTech Analytics (EQ03)

Matemática Computacional Aplicada, UniFG, Prof. Ciro Chaves.

## Equipe EQ03

| Nome | RA | Curso |
|------|----|-------|
| Fernando Rebouças Aguiar | 1012621005 | ADS |
| Flávia Silva de Lima | 1012618819 | ADS |
| Flávio Eliel Pinto Lima | 1012613631 | CCP |
| Franciele Couto Costa Souza | 1012615372 | ADS |

Semente da equipe (soma dos RAs): **4050468827**
Byte de configuração: 4050468827 mod 256 = 219 = `0xDB`. Nibble de conformidade: `0x0B` (11).

## O que foi feito

O trabalho analisa os dados de uma fintech fictícia para achar sinais de fraude. Os três arquivos CSV foram gerados com a semente da equipe, e o código foi escrito em Python usando Pandas e NumPy, sem `for` nem `while` sobre linhas.

**Etapa 1 – Bits e conjuntos.** Em cada dispositivo pegamos os 4 bits de baixo da flag (AND com `0x0F`) e comparamos com `0x0B` usando XOR. Se o resultado é 0, o acesso está íntegro. Deram 5 íntegros e 90 violados. Também procuramos dispositivos usados por mais de uma conta, e no arquivo de dispositivos não há nenhum.

**Etapa 2 – Joins.** Juntamos as transações com o cadastro de duas formas. O INNER JOIN ficou com 1456 linhas e o LEFT JOIN com 1500. As 44 linhas de diferença são transferências de 7 contas que não existem no cadastro (CTA_8801 a CTA_8807), num total de R$ 93.307,57. Depois comparamos o conjunto de contas cadastradas (120) com o de contas que enviaram transações (107): 20 ficaram ociosas e 7 eram clandestinas. A diferença simétrica deu 27, que bate com a união (127) menos a interseção (100).

**Etapa 3 – Combinatória e estatística.** Multiplicando os tipos de conta, regiões, faixas de horário e estar ou não acima do limite, chegamos a 96 perfis possíveis. Destes, 33 não aparecem nos dados. Na probabilidade condicional de alerta, o maior valor foi Madrugada com PF_Varejo (54,55%). Na comparação entre média e mediana por região, o Centro-Oeste tem a maior diferença (R$ 2.065,41), o que indica transações muito altas puxando a média.

**Etapa 4 – Grafo.** Montamos a matriz de adjacência das contas CTA_1000 a CTA_1009 e procuramos três padrões:
- auto-transferência na CTA_1001 (diagonal da matriz);
- transferências nos dois sentidos entre CTA_1000 e CTA_1002 e entre CTA_1003 e CTA_1004;
- um triângulo CTA_1005 → CTA_1006 → CTA_1007 → CTA_1005.

O grafo com esses nós destacados foi salvo em `grafo_fraude_etapa4.png`.
