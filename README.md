# Monitoramento Inteligente de Nível, Controle Automatizado de Bombeamento e Eficiência Hídrica em Reservatórios (IoT)

> **Projeto Final — Disciplina:** Objetos Inteligentes Conectados  
> **Instituição:** Universidade Presbiteriana Mackenzie  
> **Professor Orientador:** Prof. Wallace Rodrigues de Santana  
> **Alinhamento Estratégico:** Objetivo de Desenvolvimento Sustentável 6 (ODS 6 — Água Limpa e Saneamento) | **Meta 6.4**

Link do video no youtube: https://youtu.be/8cp21qH2cEA?si=egKKynS7ING522aR

Link dos Dispositivos:
Dispositivo 1: https://wokwi.com/projects/461772096672519169

Dispositivo 2: 
https://wokwi.com/projects/482803706679878657

---

## Sumário

1. [Identificação e Autoria](#1-identificação-e-autoria)
2. [Contextualização, Motivação e Alinhamento com a ODS 6](#2-contextualização-motivação-e-alinhamento-com-a-ods-6)
3. [Objetivos Gerais e Específicos](#3-objetivos-gerais-e-específicos)
4. [Arquitetura Completa da Solução](#4-arquitetura-completa-da-solução)
5. [Modelagem Matemática e Conversão de Grandezas](#5-modelagem-matemática-e-conversão-de-grandezas)
6. [Protocolo de Comunicação MQTT e Contratos de Dados (JSON)](#6-protocolo-de-comunicação-mqtt-e-contratos-de-dados-json)
7. [Motor de Regras, Lógica de Controle e Mitigação de Falsos Positivos](#7-motor-de-regras-lógica-de-controle-e-mitigação-de-falsos-positivos)
8. [Persistência de Séries Temporais (InfluxDB Cloud)](#8-persistência-de-séries-temporais-influxdb-cloud)
9. [Observabilidade e Dashboards Analíticos (Grafana Cloud)](#9-observabilidade-e-dashboards-analíticos-grafana-cloud)
10. [Estrutura Detalhada do Repositório](#10-estrutura-detalhada-do-repositório)
11. [Guia Completo de Instalação, Configuração e Reprodução](#11-guia-completo-de-instalação-configuração-e-reprodução)
12. [Roteiro de Testes e Validação Funcional](#12-roteiro-de-testes-e-validação-funcional)
13. [Solução de Problemas Comuns (Troubleshooting)](#13-solução-de-problemas-comuns-troubleshooting)
14. [Boas Práticas de Segurança e Sanitização de Credenciais](#14-boas-práticas-de-segurança-e-sanitização-de-credenciais)

---

## 1. Identificação e Autoria

| Campo | Detalhamento |
| :--- | :--- |
| **Integrante 1** | Max Martins Alvarez — TIA: `10435922` |
| **Integrante 2** | Henrique Totti Ulbricht Lapa — TIA: `10436584` |
| **Professor Orientador** | Prof. Wallace Rodrigues de Santana |
| **Curso / Disciplina** | Objetos Inteligentes Conectados — Universidade Presbiteriana Mackenzie |
| **Domínio da Aplicação** | Saneamento, Automação Predial/Industrial, Telemetria Hídrica e Eficiência Energética |


---

## 2. Contextualização, Motivação e Alinhamento com a ODS 6

### 2.1 O Problema da Gestão Reativa de Reservatórios
Em edificações residenciais, comerciais, campi universitários e instalações industriais, o abastecimento de água frequentemente depende de sistemas de recalque compostos por reservatórios inferiores (cisternas) e superiores (caixas d'água). Na prática, muitas dessas estruturas ainda operam sob regimes **reativos ou puramente eletromecânicos** (como chaves-boia convencionais sem telemetria), o que acarreta uma série de vulnerabilidades operacionais:

* **Transbordamentos silenciosos:** falhas mecânicas em boias ou contactores travados mantêm bombas ligadas após o enchimento completo, desperdiçando milhares de litros de água tratada pelo extravasor (ladrão) e gerando danos estruturais por infiltração.
* **Desabastecimento inesperado:** ausência de monitoramento contínuo impede a identificação antecipada de quedas bruscas de nível ou falhas de partida na bomba, deixando setores sem água antes que a equipe de manutenção perceba o problema.
* **Vazamentos ocultos em períodos ociosos:** rupturas em ramais ou válvulas defeituosas durante a madrugada (quando o consumo humano deveria ser próximo de zero) passam despercebidas por semanas, elevando o consumo hídrico e a fatura de água.
* **Desperdício energético:** acionamentos erráticos, ciclos curtos de partida/parada ou funcionamento contínuo sem controle elevam o consumo de energia elétrica dos conjuntos motobomba.

### 2.2 Contribuição para a ODS 6 (Meta 6.4)
O projeto endereça diretamente a **Agenda 2030 da ONU**, especificamente o **ODS 6 (Água Potável e Saneamento)** e sua **Meta 6.4**:

> *"Até 2030, aumentar substancialmente a eficiência do uso da água em todos os setores e assegurar retiradas sustentáveis e o abastecimento de água doce para enfrentar a escassez de água, e reduzir substancialmente o número de pessoas que sofrem com a escassez de água."*

Por meio da combinação de **sensoriamento contínuo**, **atuação automatizada com histerese operacional**, **detecção heurística de vazamentos noturnos** e **indicadores históricos de consumo e energia**, o sistema transforma dados brutos de nível em ações preventivas imediatas e suporte à decisão gerencial.

---

## 3. Objetivos Gerais e Específicos

### Objetivo Geral
Projetar, implementar e validar uma arquitetura IoT de ponta a ponta capaz de monitorar múltiplos reservatórios de água em tempo real, automatizar o controle de bombeamento, detectar situações críticas de transbordamento e vazamento, notificar operadores remotamente e consolidar indicadores operacionais e gerenciais em nuvem.

### Objetivos Específicos
1. **Desenvolver nós de borda escalonáveis (Edge/IoT)** baseados em microcontrolador **ESP32** (simulados no ambiente **Wokwi**), capazes de calcular nível percentual, volume útil em litros e distância simulada ao espelho d'água, publicando telemetria estruturada em JSON via **MQTT**.
2. **Implementar comunicação bidirecional desacoplada** utilizando hierarquia de tópicos MQTT (`reservatorios/{local_id}/{caixa_id}/...`), permitindo controle independente de bombas e alarmes para múltiplos reservatórios (`caixa_01` e `caixa_02`).
3. **Construir um motor de regras centralizado no Node-RED** (hospedado em nuvem **AWS EC2**), aplicando histerese de bombeamento ($\le 20\%$ liga; $\ge 95\%$ desliga), detecção de risco crítico de transbordo ($> 98\%$), análise de vazamento na madrugada ($0\text{h}$ às $5\text{h}$) e controle anti-spam (*cooldown* de 15 minutos).
4. **Integrar alertas instantâneos via Telegram (CallMeBot)** para resposta rápida da equipe operacional diante de eventos anômalos ou mudanças críticas de estado.
5. **Persistir séries temporais no InfluxDB Cloud** utilizando o formato *Line Protocol* via API HTTP v2, garantindo retenção histórica e rastreabilidade por tags (`local_id`, `caixa_id`, `evento`).
6. **Disponibilizar painéis analíticos no Grafana Cloud** divididos em visão **Operacional** (tempo real e últimas 24 horas) e **Gerencial** (janela de 7 dias, consumo agregado, eventos evitados e estimativa de consumo energético).

---

## 4. Arquitetura Completa da Solução

A arquitetura foi desenhada seguindo o paradigma **Publish/Subscribe** combinado com processamento orientado a eventos (*Event-Driven Architecture*), garantindo baixo acoplamento entre os dispositivos de campo, a camada de regras e os serviços de persistência e visualização.

```text
+-----------------------------------------------------------------------------------+
|                        CAMADA DE CAMPO / SIMULAÇÃO (WOKWI)                        |
|                                                                                   |
|   +-----------------------------------+   +-----------------------------------+   |
|   |       Nó 1: ESP32 (caixa_01)      |   |       Nó 2: ESP32 (caixa_02)      |   |
|   |  - Local: bloco_a                 |   |  - Local: bloco_a                 |   |
|   |  - Sensor: Potenciômetro (GPIO34) |   |  - Sensor: Potenciômetro (GPIO34) |   |
|   |  - Atuador: Bomba (LED_BUILTIN)   |   |  - Atuador: Bomba (LED_BUILTIN)   |   |
|   +-----------------+-----------------+   +-----------------+-----------------+   |
+---------------------|---------------------------------------|---------------------+
                      | MQTT Publish (QoS 0/1)                | MQTT Subscribe
                      | reservatorios/bloco_a/+/nivel         | .../bomba/cmd | .../alarme
                      v                                       ^
+-----------------------------------------------------------------------------------+
|                     BROKER MQTT EM NUVEM (broker.hivemq.com)                      |
|                         Porta TCP: 1883 | Protocolo: v3.1.1                       |
+-----------------------------------------+-----------------------------------------+
                                          | Wildcard Subscribe:
                                          | reservatorios/+/+/nivel
                                          v
+-----------------------------------------------------------------------------------+
|                 CAMADA DE ORQUESTRAÇÃO E REGRAS (AWS EC2 - NODE-RED)              |
|                                                                                   |
|   [mqtt in] ---> [json parser] ---> [function 1: Motor de Regras & Roteamento]    |
|                                        |              |              |            |
|                         +--------------+              |              +-------+    |
|                         | (Saída 1: MQTT)             | (Saída 2: HTTP)      |    |
|                         v                             v                      |    |
|                    [mqtt out]               [Telegram / CallMeBot]           |    |
|               (bomba/cmd | alarme)           (Alertas c/ Cooldown)           |    |
|                                                                              |    |
|                                                               (Saída 3: HTTP)|    |
|                                                                              v    |
+------------------------------------------------------------------------------|----+
                                                                               |
                                      HTTP POST /api/v2/write (Line Protocol)  |
                                                                               v
+-----------------------------------------------------------------------------------+
|               PERSISTÊNCIA DE SÉRIES TEMPORAIS (INFLUXDB CLOUD)                   |
|   Bucket: ObjetosInteligentes (Retenção: 30 dias)                                 |
|   Measurement: telemetria_reservatorio                                            |
|   Tags: local_id, caixa_id, evento | Fields: nivel_pct, volume_l, distancia_cm... |
+-----------------------------------------+-----------------------------------------+
                                          | Query Engine (SQL / Flux)
                                          v
+-----------------------------------------------------------------------------------+
|                 VISUALIZAÇÃO E ANALYTICS (GRAFANA CLOUD)                          |
|   - Dashboard Operacional (24h): Nível %, Volume (L), Estado Bomba, Limiares      |
|   - Dashboard Gerencial (7d): Consumo Diário, Perfil Noturno, Eventos, Energia    |
+-----------------------------------------------------------------------------------+
```

### Descrição Detalhada dos Componentes

1. **Dispositivos ESP32 no Wokwi (`caixa_01` e `caixa_02`):**
   * Executam firmware escrito em C++ (framework Arduino) utilizando as bibliotecas `WiFi.h`, `PubSubClient.h` e `ArduinoJson.h`.
   * Conectam-se à rede virtual `Wokwi-GUEST` e estabelecem sessão persistente com o broker `broker.hivemq.com`, utilizando identificadores únicos (`esp32-res-{local_id}-{caixa_id}-{random}`) para evitar colisões de *Client ID*.
   * Realizam leitura analógica de 12 bits (`0` a `4095`) no pino `GPIO 34` a cada `5.000 ms`, convertendo o sinal bruto em grandezas físicas calibradas.
2. **Broker MQTT (`broker.hivemq.com`):**
   * Atua como barramento central de mensagens entre a borda e a nuvem, desacoplando produtores e consumidores e permitindo que novos reservatórios sejam adicionados sem reconfigurar o servidor.
3. **Node-RED em Instância AWS EC2:**
   * Executa o fluxo de processamento contínuo na aba `Objetos Inteligentes`.
   * Mantém contexto em memória (`flow.get("estadosCaixas")`) indexado por `{local_id}_{caixa_id}` para armazenar janelas deslizantes de histórico (últimos 65 minutos) e carimbos de tempo (`timestamps`) dos últimos alertas enviados por regra.
4. **Telegram via CallMeBot API:**
   * Canal de mensageria instantânea acionado via requisições HTTP `GET` sempre que uma regra crítica ou operacional é ativada fora da janela de *cooldown*.
5. **InfluxDB Cloud (AWS `us-east-1`):**
   * Banco de dados orientado a séries temporais (*Time-Series Database — TSDB*) otimizado para alta taxa de ingestão e consultas temporais agregadas.
6. **Grafana Cloud:**
   * Camada de inteligência operacional e gerencial conectada diretamente ao bucket `ObjetosInteligentes` para exibição de KPIs, séries temporais e indicadores de eficiência hídrica e energética.

---

## 5. Modelagem Matemática e Conversão de Grandezas

Para representar fielmente a física de um reservatório cilíndrico ou prismático de seção reta uniforme monitorado por um sensor ultrassônico instalado no topo, o firmware do ESP32 aplica as seguintes equações:

### 5.1 Parâmetros Físicos Configurados no Firmware
* **Altura útil da coluna d'água ($H_{\text{útil}}$):** $100{,}0\text{ cm}$
* **Folga superior / zona morta do sensor ($d_{\text{folga}}$):** $10{,}0\text{ cm}$
* **Capacidade volumétrica nominal ($V_{\max}$):** $1000{,}0\text{ L}$
* **Resolução do conversor analógico-digital (ADC ESP32):** $12\text{ bits}$ ($0 \le \text{ADC} \le 4095$)

### 5.2 Equações de Conversão
1. **Nível Percentual ($N_{\%}$):**
   $$N_{\%} = \left(\frac{\text{ADC}}{4095{,}0}\right) \times 100{,}0$$

2. **Volume Armazenado em Litros ($V_{\text{L}}$):**
   $$V_{\text{L}} = \left(\frac{N_{\%}}{100{,}0}\right) \times V_{\max}$$

3. **Distância Simulada do Sensor ao Espelho d'Água ($d_{\text{cm}}$):**
   $$d_{\text{cm}} = d_{\text{folga}} + \left(\frac{100{,}0 - N_{\%}}{100{,}0}\right) \times H_{\text{útil}}$$
   *Quando $N_{\%} = 100\%$, $d_{\text{cm}} = 10{,}0\text{ cm}$ (folga mínima de segurança). Quando $N_{\%} = 0\%$, $d_{\text{cm}} = 110{,}0\text{ cm}$ (fundo do reservatório).*

4. **Estimativa de Consumo de Energia Elétrica no Grafana ($E$):**
   $$E = P_{\text{nominal}} \times t_{\text{ligada}}$$
   Onde $P_{\text{nominal}}$ representa a potência elétrica nominal da motobomba (em $\text{kW}$) e $t_{\text{ligada}}$ representa o tempo acumulado em que `bomba_ligada == 1` no intervalo analisado (em horas), resultando no consumo em $\text{kWh}$.

---

## 6. Protocolo de Comunicação MQTT e Contratos de Dados (JSON)

A hierarquia de tópicos foi projetada para suportar múltiplas edificações (`local_id`) e múltiplos reservatórios por edificação (`caixa_id`):

| Direção | Tópico MQTT | QoS | Retain | Descrição e Exemplo de Payload |
| :--- | :--- | :---: | :---: | :--- |
| **ESP32 $\rightarrow$ Node-RED** | `reservatorios/{local_id}/{caixa_id}/nivel` | `0` / `2` | `false` | Publicação periódica (5 s) da telemetria completa do reservatório. |
| **Node-RED $\rightarrow$ ESP32** | `reservatorios/{local_id}/{caixa_id}/bomba/cmd` | `0` | `false` | Comando remoto de acionamento (`"ON"`) ou desligamento (`"OFF"`) da bomba. |
| **ESP32 $\rightarrow$ Broker** | `reservatorios/{local_id}/{caixa_id}/bomba/estado` | `0` | `true` | Confirmação retida do estado atual da bomba após comando ou reconexão. |
| **Node-RED $\rightarrow$ ESP32** | `reservatorios/{local_id}/{caixa_id}/alarme` | `0` | `false` | Sinalização crítica de risco de transbordamento (`"ON"`). |

### Exemplos de Payloads JSON

**1. Telemetria publicada pelo dispositivo (`reservatorios/bloco_a/caixa_01/nivel`):**
```json
{
  "local_id": "bloco_a",
  "caixa_id": "caixa_01",
  "distancia_cm": 85.9,
  "nivel_pct": 24.1,
  "volume_l": 240.5,
  "bomba_ligada": false
}
```

**2. Confirmação de estado da bomba (`reservatorios/bloco_a/caixa_01/bomba/estado`):**
```json
{
  "local_id": "bloco_a",
  "caixa_id": "caixa_01",
  "estado": "ON"
}
```

---

## 7. Motor de Regras, Lógica de Controle e Mitigação de Falsos Positivos

O coração decisório da aplicação reside no nó `function 1` do Node-RED. Ele processa cada mensagem recebida de forma determinística, atualiza o histórico temporal por caixa e decide as saídas de atuação, alerta e persistência.

| Regra | Condição Lógica | Ação MQTT (Saída 1) | Evento Registrado (`evento`) | Notificação Telegram (Saída 2) |
| :--- | :--- | :--- | :--- | :--- |
| **0. Operação Normal** | $20\% < \text{nível} < 95\%$ (sem vazamento) | *Nenhuma* (`null`) | `normal` | *Nenhuma* (`null`) |
| **1. Nível Baixo (Abastecimento)** | `nivel <= 20` **E** `!bombaLigada` | `.../bomba/cmd` $\rightarrow$ `"ON"` | `nivel_baixo_bomba_on` | `[bloco_a/caixa_01] Nível baixo (18.5%, 185L). Bomba ligada (ON).` |
| **2. Nível Alto (Histerese Superior)** | `nivel >= 95` **E** `bombaLigada` | `.../bomba/cmd` $\rightarrow$ `"OFF"` | `cheio_bomba_off_transbordo_evitado` | `[bloco_a/caixa_01] Reservatório cheio (96.0%). Bomba desligada (OFF) — transbordamento evitado.` |
| **3. Risco Crítico de Transbordo** | `nivel > 98` | `.../alarme` $\rightarrow$ `"ON"` | `risco_transbordo` | `[ALERTA CRÍTICO - bloco_a/caixa_01] Risco de transbordo! Nível em 99.2%. Verifique possível falha no relé/acionamento.` |
| **4. Vazamento na Madrugada** | `0 <= horaAtual < 5` **E** `!bombaLigada` **E** `(nivel_1h_atras - nivel) >= 5` | *Nenhuma* (`null`) | `possivel_vazamento` | `Possível vazamento: queda de 6.2% em 1 h com a bomba desligada. Nível: 64.0% (bloco_a/caixa_01).` |

### Mecanismos de Estabilidade Implementados
* **Histerese de Bombeamento ($20\%$ a $95\%$):** impede o efeito *chattering* (liga/desliga frenético da bomba quando o nível oscila próximo a um único limiar), preservando a vida útil do motor e do relé.
* **Janela Deslizante de Histórico (65 minutos):** armazena pares `{ ts, nivel }` em memória de fluxo e descarta automaticamente amostras mais antigas que 65 minutos, buscando uma leitura de referência com pelo menos 55 minutos de defasagem para calcular a taxa de queda horária na madrugada.
* **Cooldown Anti-Spam (15 minutos):** cada regra (`nivel_baixo`, `nivel_cheio`, `transbordo`, `vazamento`) possui um temporizador independente por caixa (`COOLDOWN_MS = 15 * 60 * 1000`). Enquanto o comando MQTT e a gravação no banco continuam operando continuamente, novas mensagens no Telegram para a mesma regra só são disparadas após 15 minutos, evitando sobrecarga de notificações no celular do operador.

---

## 8. Persistência de Séries Temporais (InfluxDB Cloud)

A gravação no **InfluxDB Cloud** é realizada diretamente via API REST v2 (`POST /api/v2/write?org={ORG}&bucket={BUCKET}&precision=s`) utilizando o formato nativo **Line Protocol**, o que elimina dependências de nós de terceiros desatualizados e garante transparência total sobre os tipos de dados gravados.

### Estrutura do Ponto Gravado (`Line Protocol`)
```text
telemetria_reservatorio,local_id=bloco_a,caixa_id=caixa_01,evento=normal nivel_pct=24.1,volume_l=240.5,distancia_cm=85.9,bomba_ligada=0i,alerta_disparado=0i
```

### Dicionário de Dados (`telemetria_reservatorio`)

| Elemento | Classificação | Tipo de Dado | Descrição |
| :--- | :---: | :---: | :--- |
| `telemetria_reservatorio` | **Measurement** | String | Tabela lógica que agrupa todas as séries temporais dos reservatórios. |
| `local_id` | **Tag** (Indexada) | String | Identificador da edificação ou setor (ex.: `bloco_a`). |
| `caixa_id` | **Tag** (Indexada) | String | Identificador único do reservatório (ex.: `caixa_01`, `caixa_02`). |
| `evento` | **Tag** (Indexada) | String | Classificação semântica do estado no instante da leitura (`normal`, `nivel_baixo_bomba_on`, etc.). |
| `nivel_pct` | **Field** | Float | Percentual de preenchimento do reservatório ($0{,}0$ a $100{,}0\%$). |
| `volume_l` | **Field** | Float | Volume estimado armazenado em litros ($0{,}0$ a $1000{,}0\text{ L}$). |
| `distancia_cm` | **Field** | Float | Distância simulada entre o sensor e a superfície da água em centímetros. |
| `bomba_ligada` | **Field** | Integer (`0i`/`1i`) | Estado operacional da bomba (`0` = desligada, `1` = ligada). |
| `alerta_disparado` | **Field** | Integer (`0i`/`1i`) | Indica se houve disparo efetivo de alerta para o Telegram naquele ciclo (`0` ou `1`). |

---

## 9. Observabilidade e Dashboards Analíticos (Grafana Cloud)

A camada de visualização no **Grafana Cloud** consome os dados do bucket `ObjetosInteligentes` (retenção de 30 dias) e organiza a tomada de decisão em dois níveis:

### 9.1 Dashboard Operacional (Monitoramento em Tempo Real e Últimas 24h)
* **Indicadores Instantâneos (Stat / Gauge):** nível percentual atual (`nivel_pct`), volume disponível em litros (`volume_l`) e status binário da motobomba (`bomba_ligada`) segregados por `caixa_01` e `caixa_02`.
* **Série Temporal de Nível (24h):** curva contínua de `nivel_pct` com **linhas de referência (thresholds)** horizontais destacadas em **20%** (acionamento da bomba) e **95%** (corte automático), sobreposta ao estado de funcionamento da bomba.
* **Log de Eventos Recentes:** tabela cronológica filtrada por `evento != 'normal'` para rastrear acionamentos, cortes e alarmes.

### 9.2 Dashboard Gerencial (Análise Consolidada — Janela de 7 Dias)
* **Consumo Diário de Água (L/dia) vs. Meta/Referência:** cálculo da variação negativa acumulada de volume nos períodos em que a bomba está desligada, permitindo comparar o consumo real diário com o patamar de referência operacional.
* **Perfil Horário Médio de Consumo (L/h) com Destaque Noturno:** identifica padrões de pico diurno e evidencia anomalias na faixa crítica da madrugada (`00h00` às `05h00`).
* **Indicadores de Confiabilidade e Prevenção de Perdas:** contagem total de **transbordamentos evitados** (`evento = 'cheio_bomba_off_transbordo_evitado'`), **alertas críticos de transbordo** (`evento = 'risco_transbordo'`) e **possíveis vazamentos detectados** (`evento = 'possivel_vazamento'`).
* **Estimativa de Consumo Energético ($\text{kWh}$):** integração do tempo em que `bomba_ligada = 1` multiplicado pela potência nominal configurada do conjunto motobomba ($E = P_{\text{nominal}} \times t_{\text{ligada}}$).

---

## 10. Estrutura Detalhada do Repositório

```text
iot-reservatorios-ods6-n2/
├── .gitignore                  # Exclusão de node_modules, logs, chaves privadas (.pem/.key) e arquivos .env
├── README.md                   # Documentação técnica completa, arquitetura e guia de reprodução
├── INSTALL.md                  # Guia rápido de instalação e execução passo a passo
├── docs/
│   └── arquitetura_e_regras.md # Especificação resumida de tópicos MQTT, schema InfluxDB e painéis
├── node-red/
│   ├── flows.json              # Fluxo completo exportado do Node-RED (com credenciais sanitizadas)
│   └── function_regras.js      # Código JavaScript isolado do nó de regras e integração HTTP/MQTT
└── wokwi/
    ├── caixa_01/
    │   ├── sketch.ino          # Firmware ESP32 configurado para LOCAL_ID="bloco_a" e CAIXA_ID="caixa_01"
    │   ├── diagram.json        # Definição do circuito virtual no Wokwi (ESP32 + Potenciômetro no GPIO 34)
    │   └── libraries.txt       # Lista de dependências do Wokwi (PubSubClient, ArduinoJson)
    └── caixa_02/
        ├── sketch.ino          # Firmware ESP32 configurado para LOCAL_ID="bloco_a" e CAIXA_ID="caixa_02"
        ├── diagram.json        # Definição do circuito virtual no Wokwi para o segundo reservatório
        └── libraries.txt       # Lista de dependências do Wokwi (PubSubClient, ArduinoJson)
```

---

## 11. Guia Completo de Instalação, Configuração e Reprodução

Siga atentamente as etapas abaixo para reproduzir o ambiente completo de ponta a ponta.

### Etapa 1: Pré-requisitos de Software e Contas em Nuvem
1. **Git** instalado na máquina local (opcional, caso opte por clonar via terminal).
2. **Conta gratuita no Wokwi** (`https://wokwi.com`) para rodar as simulações do ESP32.
3. **Ambiente Node.js + Node-RED:**
   * Pode ser executado localmente (Windows, Linux ou macOS) ou em uma instância **AWS EC2** (como utilizado na validação oficial do projeto).
   * Requer **Node.js v18+** e acesso de saída para internet nas portas **1883/TCP** (MQTT) e **443/TCP** (HTTPS para Telegram e InfluxDB Cloud).
4. **Conta no InfluxDB Cloud** (`https://cloud2.influxdata.com`):
   * Crie uma organização e um **Bucket** chamado `ObjetosInteligentes` (com retenção definida para `30 days`).
   * Anote seu **Cluster URL** (ex.: `https://us-east-1-1.aws.cloud2.influxdata.com`) e seu **Organization ID** (ex.: `a3e7c6a1f7841a0e`).
   * Em **Load Data $\rightarrow$ API Tokens $\rightarrow$ Generate API Token $\rightarrow$ Custom API Token**, gere um token com permissão de **Write** no bucket `ObjetosInteligentes` (e outro ou o mesmo com permissão de **Read** para o Grafana).
5. **Conta no Telegram com CallMeBot habilitado:**
   * No Telegram, inicie uma conversa com `@CallMeBot_txtbot` e envie `/start` para autorizar o envio de mensagens para o seu `@usuario` do Telegram.
6. **Conta no Grafana Cloud** (`https://grafana.com`) para criação e visualização dos dashboards.

---

### Etapa 2: Clonar o Repositório
Abra seu terminal e execute:

```bash
git clone https://github.com/SEU_USUARIO/iot-reservatorios-ods6-n2.git
cd iot-reservatorios-ods6-n2
```

---

### Etapa 3: Configurar e Executar os Nós no Wokwi (`caixa_01` e `caixa_02`)
1. Acesse `https://wokwi.com`, faça login e clique em **New Project $\rightarrow$ ESP32**.
2. Renomeie o projeto para **`Reservatorio - Caixa 01`** e preencha os três arquivos do projeto utilizando o conteúdo da pasta `wokwi/caixa_01/`:
   * **`sketch.ino`:** cole o código de `wokwi/caixa_01/sketch.ino`.
   * **`diagram.json`:** cole a definição de hardware de `wokwi/caixa_01/diagram.json` (ESP32 DevKit v1 com potenciômetro conectado ao `GPIO 34`, `3V3` e `GND`).
   * **`libraries.txt`:** adicione as bibliotecas `PubSubClient` e `ArduinoJson`.
3. Repita o processo criando um segundo projeto chamado **`Reservatorio - Caixa 02`** com os arquivos de `wokwi/caixa_02/`, conferindo no início do `sketch.ino` que a identificação está configurada para o segundo reservatório:
   ```cpp
   const char* LOCAL_ID = "bloco_a";
   const char* CAIXA_ID = "caixa_02";
   ```
4. Clique no botão verde **Start Simulation (Play)** nas duas abas do Wokwi e observe o **Serial Monitor**:
   * Confirme a mensagem `Wi-Fi Conectado!` e `Conectado ao HiveMQ!`.
   * Verifique as publicações a cada 5 segundos:
     ```text
     [TX] reservatorios/bloco_a/caixa_01/nivel -> {"local_id":"bloco_a","caixa_id":"caixa_01","distancia_cm":53.0,"nivel_pct":57.0,"volume_l":570.0,"bomba_ligada":false}
     ```

---

### Etapa 4: Instalar, Importar e Configurar o Node-RED
1. Caso ainda não tenha o Node-RED instalado na sua máquina ou instância AWS EC2, instale-o via terminal:
   ```bash
   npm install -g --unsafe-perm node-red
   ```
2. Inicie o servidor Node-RED:
   ```bash
   node-red
   ```
3. Abra o editor visual no navegador acessando `http://127.0.0.1:1880` (ou `http://<IP_PUBLICO_EC2>:1880` caso esteja usando AWS EC2 com a porta `1880` liberada no *Security Group*).
4. Importe o fluxo do projeto:
   * Clique no menu **$\equiv$** (canto superior direito) $\rightarrow$ **Import**.
   * Selecione o arquivo `node-red/flows.json` (ou cole seu conteúdo JSON) e clique em **Import**.
5. Configure suas credenciais reais no nó de regras:
   * Dê duplo clique no nó **`function 1`**.
   * Localize o bloco de configuração no início do script e substitua os placeholders pelos seus dados reais:
     ```javascript
     const CALLMEBOT_USER = "@seu_usuario_telegram";
     const INFLUX_URL     = "https://us-east-1-1.aws.cloud2.influxdata.com";
     const INFLUX_ORG     = "SEU_ORG_ID_INFLUX";
     const INFLUX_BUCKET  = "ObjetosInteligentes";
     const INFLUX_TOKEN   = "SEU_TOKEN_DE_ESCRITA_AQUI";
     ```
   * Clique em **Done**.
6. Clique no botão vermelho **Deploy** (canto superior direito) para ativar o fluxo.
7. Verifique na aba **Debug** (ícone de inseto à direita):
   * O nó `mqtt in` deve exibir status verde `connected`.
   * O nó `debug InfluxDB` deve retornar string vazia (`""`) com status HTTP `204` (indicando gravação bem-sucedida sem erros de autorização).

---

### Etapa 5: Validar a Ingestão de Dados no InfluxDB Cloud
1. Acesse sua conta no **InfluxDB Cloud** e navegue até **Data Explorer** no menu lateral esquerdo.
2. No painel **Schema Browser**, selecione o bucket **`ObjetosInteligentes`**.
3. No editor de consulta (modo **SQL**), cole e execute:
   ```sql
   SELECT * FROM telemetria_reservatorio ORDER BY time DESC LIMIT 20
   ```
4. Confirme que os registros de `caixa_01` e `caixa_02` estão sendo exibidos com todas as colunas esperadas (`time`, `local_id`, `caixa_id`, `evento`, `nivel_pct`, `volume_l`, `distancia_cm`, `bomba_ligada`, `alerta_disparado`).

---

### Etapa 6: Conectar e Configurar os Painéis no Grafana Cloud
1. No **Grafana Cloud**, acesse **Connections $\rightarrow$ Data sources $\rightarrow$ Add new data source** e escolha **InfluxDB**.
2. Preencha os parâmetros de conexão:
   * **Query Language:** `SQL` (ou `Flux`, conforme sua preferência de consulta no Grafana).
   * **URL:** `https://us-east-1-1.aws.cloud2.influxdata.com`
   * **Organization:** seu `Org ID` do InfluxDB Cloud.
   * **Token:** seu API Token com permissão de leitura (`Read`) no bucket `ObjetosInteligentes`.
   * **Default Bucket:** `ObjetosInteligentes`.
3. Clique em **Save & test** e valide a mensagem de sucesso (*Data source is working*).
4. Crie os dois dashboards do projeto (`Operacional` e `Gerencial - 7 dias`) utilizando consultas sobre a measurement `telemetria_reservatorio`, por exemplo:
   ```sql
   SELECT time, caixa_id, nivel_pct, volume_l, bomba_ligada
   FROM telemetria_reservatorio
   WHERE $__timeFilter(time)
   ORDER BY time ASC
   ```

---

## 12. Roteiro de Testes e Validação Funcional

Para comprovar o funcionamento completo do sistema durante demonstrações ou auditorias técnicas, execute os 4 cenários abaixo diretamente nos potenciômetros do Wokwi:

| Cenário de Teste | Procedimento no Wokwi | Resultado Esperado no Sistema |
| :--- | :--- | :--- |
| **1. Acionamento Automático (Nível Baixo)** | Gire o potenciômetro do `caixa_01` até que `nivel_pct <= 20.0%` com a bomba desligada. | Node-RED publica `"ON"` em `.../bomba/cmd`; LED interno (`LED_BUILTIN`) do ESP32 acende; Serial exibe `[RX] .../bomba/cmd -> ON`; Telegram recebe alerta de nível baixo; InfluxDB grava `evento=nivel_baixo_bomba_on` e `bomba_ligada=1`. |
| **2. Corte Automático (Prevenção de Transbordo)** | Com a bomba ligada, gire o potenciômetro até `nivel_pct >= 95.0%` (entre $95\%$ e $98\%$). | Node-RED publica `"OFF"` em `.../bomba/cmd`; LED do ESP32 apaga; Telegram notifica desligamento da bomba; InfluxDB grava `evento=cheio_bomba_off_transbordo_evitado` e `bomba_ligada=0`. |
| **3. Alarme Crítico de Transbordo** | Gire o potenciômetro até o máximo (`nivel_pct > 98.0%`). | Node-RED publica `"ON"` em `.../alarme`; Serial do ESP32 imprime `[ALARME] Estado: ON`; Telegram dispara alerta crítico de risco de transbordo; InfluxDB grava `evento=risco_transbordo`. |
| **4. Escalabilidade Multi-Caixa** | Varie o potenciômetro do `caixa_02` independentemente do `caixa_01`. | Node-RED processa ambos os fluxos sem interferência cruzada; comandos são roteados exclusivamente para `caixa_02`; InfluxDB e Grafana distinguem ambas as séries pela tag `caixa_id`. |

---

## 13. Solução de Problemas Comuns (Troubleshooting)

* **Erro `{"code":"unauthorized","message":"unauthorized access"}` no Node-RED ao gravar no InfluxDB:**
  * *Causa:* o token inserido em `INFLUX_TOKEN` possui apenas permissão de leitura (`Read`), foi revogado ou pertence a outra organização.
  * *Solução:* gere um novo token com permissão explícita de **Write** no bucket `ObjetosInteligentes`, atualize a constante `INFLUX_TOKEN` na `function 1` e clique em **Deploy**.
* **Erro de sintaxe SQL no Data Explorer do InfluxDB (`ParserError: Expected: an SQL statement`):**
  * *Causa:* caracteres residuais ou barra invertida (`\`) inseridos automaticamente no editor de consulta.
  * *Solução:* limpe completamente a caixa de consulta e digite `SELECT * FROM telemetria_reservatorio ORDER BY time DESC LIMIT 20`.
* **Comandos da bomba não chegam ao ESP32:**
  * *Causa:* divergência entre `LOCAL_ID` / `CAIXA_ID` no firmware e os tópicos assinados, ou desconexão temporária no broker público.
  * *Solução:* verifique no *Serial Monitor* se o ESP32 imprimiu `Conectado ao HiveMQ!` e confira se o nó `mqtt out` no Node-RED está com os campos *Topic* e *QoS* em branco (para utilizar dinamicamente o `msg.topic` gerado pela `function 1`).
* **Alerta no Telegram não dispara em testes consecutivos:**
  * *Causa:* comportamento esperado do mecanismo de **cooldown de 15 minutos** por regra e por reservatório.
  * *Solução:* aguarde o intervalo de 15 minutos ou reinicie o fluxo (redeploy modificando o nó) para zerar o contexto em memória `estadosCaixas` durante testes rápidos.

---

## 14. Boas Práticas de Segurança e Sanitização de Credenciais

Por questões de segurança da informação, **nenhuma credencial real, chave privada ou token de autenticação** é versionado neste repositório Git:

1. No arquivo `node-red/flows.json` e em `node-red/function_regras.js`, os campos sensíveis estão substituídos por placeholders (`"SEU_INFLUX_TOKEN_AQUI"`, `"SEU_ORG_ID_INFLUX"`, `"@usuario_exemplo"`).
2. O arquivo `.gitignore` bloqueia o envio acidental de arquivos `.env`, chaves `.pem`/`.key`, logs e dependências locais (`node_modules/`).
3. Antes de qualquer `git push`, revise sempre o `git diff` para assegurar que tokens ativos do InfluxDB Cloud e identificadores pessoais do CallMeBot permaneçam apenas no ambiente de execução (instância AWS EC2).
