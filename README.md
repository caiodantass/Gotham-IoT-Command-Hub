# End-to-End IoT Telemetry & Home Automation Ecosystem

[![MCU](https://img.shields.io/badge/MCU-ESP32--S3-blue.svg)](https://www.espressif.com/)
[![Framework](https://img.shields.io/badge/Firmware-ESP--IDF%20%7C%20FreeRTOS-E7352C.svg?logo=espressif&logoColor=white)](https://idf.espressif.com/)
[![Protocol](https://img.shields.io/badge/Protocol-MQTT%20(Mosquitto)-660066.svg?logo=eclipse-mosquitto&logoColor=white)](https://mosquitto.org/)
[![Gateway](https://img.shields.io/badge/Gateway-Raspberry%20Pi%20(Linux)-A22846.svg?logo=raspberrypi&logoColor=white)](https://www.raspberrypi.com/)
[![Infra](https://img.shields.io/badge/Infra-Docker%20Compose-2496ED.svg?logo=docker&logoColor=white)](https://www.docker.com/)
[![Automation](https://img.shields.io/badge/Platform-Home%20Assistant-18BCF2.svg?logo=home-assistant&logoColor=white)](https://www.home-assistant.io/)

Arquitetura completa de **Internet das Coisas (IoT)** desenvolvida de ponta a ponta — da camada de borda em microcontroladores **ESP32-S3 (C / FreeRTOS / ESP-IDF)** até infraestrutura containerizada com **Docker Compose**, broker **Eclipse Mosquitto**, plataforma **Home Assistant Core** e automações orientadas a eventos.

O ecossistema implementa um sistema distribuído de acionamento crítico, monitoramento de saúde e auditoria em tempo real (temática **Bat-Sinal / DPGC**), evoluindo de forma incremental em quatro estágios arquiteturais: comunicação borda-a-borda via MQTT, gateway Linux embarcado em Raspberry Pi, dashboard web full-stack (React + Node.js + MySQL) e industrialização final com Home Assistant e Lovelace.

> **Firmware do Nó de Borda:** O código-fonte modular em C/ESP-IDF do botão físico (**Node A — Bat-Button**) está hospedado no repositório dedicado [**caiodantass/Bat_botao**](https://github.com/caiodantass/Bat_botao).

---

## Ecossistema Conectado (Repositórios)

| Componente | Repositório | Descrição |
| :--- | :--- | :--- |
| **Hub Central & Infraestrutura (Este Repo)** | [caiodantass/Gotham-IoT-Command-Hub](https://github.com/caiodantass/Gotham-IoT-Command-Hub) | Arquitetura evolutiva (4 fases), Docker Compose, configurações do Mosquitto/Home Assistant, relatórios técnicos e vídeos de demonstração. |
| **Node A — Bat-Button (Firmware)** | [caiodantass/Bat_botao](https://github.com/caiodantass/Bat_botao) | Firmware ESP32-S3 (C / FreeRTOS / ESP-IDF) com botão físico no GPIO 4, debounce, sincronização bidirecional, LWT e heartbeat JSON. |
| **Node B — Bat-Sinal (Firmware Atuador)** | [RafaelBerg/Bat_sinal](https://github.com/RafaelBerg/Bat_sinal) | Firmware ESP32-S3 atuador do refletor LED (GPIO 10), assinatura MQTT, LWT e heartbeat. |
| **Central de Inteligência Web (Fase 3)** | [RafaelBerg/IOT-Web](https://github.com/RafaelBerg/IOT-Web) | Aplicação Full-Stack (React, Vite, Node.js, Express, Socket.IO e MySQL) com histórico de 24h e comando remoto. |
| **Espelho da Stack Final** | [RafaelBerg/Iot-Projeto-Final](https://github.com/RafaelBerg/Iot-Projeto-Final) | Infraestrutura colaborativa do Projeto Final (Docker Compose + YAMLs do Home Assistant). |

---

## Arquitetura End-to-End do Sistema

```mermaid
flowchart TD
    subgraph Edge["Camada de Borda (ESP32-S3 · ESP-IDF · FreeRTOS)"]
        NODEA["Node A — Bat-Button<br/>caiodantass/Bat_botao<br/>GPIO 4 · Debounce · LWT · Heartbeat"]
        NODEB["Node B — Bat-Sinal<br/>RafaelBerg/Bat_sinal<br/>GPIO 10 (LED) · LWT · Heartbeat"]
        AP(("Roteador Wi-Fi Local<br/>Rede Privada"))
        NODEA <-->|Wi-Fi STA| AP
        NODEB <-->|Wi-Fi STA| AP
    end

    subgraph Broker["Camada de Mensageria (Raspberry Pi ou Docker)"]
        AP <-->|MQTT TCP :1883| MOSQ["Eclipse Mosquitto<br/>QoS 1 · Retain · LWT"]
    end

    subgraph Platform["Camada de Automação & Inteligência (Projeto Final)"]
        MOSQ <-->|Rede Docker| HA["Home Assistant Core :8123"]
        HA --> SQLITE[("SQLite Recorder<br/>Histórico 24h")]
        HA --> AUTO["Automações Críticas<br/>Auto-off 30s · Alerta Botão · Alerta Offline"]
        HA --> UI["Dashboard Lovelace<br/>Controle Bidirecional & Logbook"]
    end

    subgraph Web["Camada Web Full-Stack (Fase 3)"]
        MOSQ <-->|MQTT Client| NODEJS["Backend Node.js + Socket.IO"]
        NODEJS --> MYSQL[("MySQL<br/>signal_events & heartbeats")]
        NODEJS <--> REACT["Dashboard React + Vite"]
    end
```

---

## Evolução Arquitetural & Mapa de Fases

| Fase | Módulo | Foco Técnico & Entregas | Documentação / Evidências |
| :-: | :--- | :--- | :---: |
| **00** | **Prototipação em Simulador** | Simulação de circuito e lógica embarcada em nuvem via Wokwi | [Pasta](00-wokwi-hardware-simulation/) · [Simular no Wokwi](https://wokwi.com/projects/474274577019362305) |
| **01** | **Comunicação Borda-a-Borda** | Dois nós ESP32-S3 (`Bat_botao` e `Bat_sinal`) trocando comandos e heartbeats via MQTT | [README.md](01-esp32-mqtt-edge-communication/README.md) |
| **02** | **Gateway Linux Embarcado** | Broker Mosquitto dedicado em **Raspberry Pi**, rede privada e log de auditoria caixa-preta | [Relatório](02-raspberry-pi-mqtt-gateway/relatorio.md) · [Vídeo](02-raspberry-pi-mqtt-gateway/video.mp4) |
| **03** | **Central de Inteligência Web** | Dashboard **React** + **Node.js/Socket.IO** + **MySQL** com histórico 24h e comando reverso | [README](03-fullstack-iot-web-dashboard/README.md) · [Relatório](03-fullstack-iot-web-dashboard/relatorio.md) |
| **04** | **Central de Comando (Final)** | **Docker Compose** (Mosquitto + Home Assistant), Lovelace, SQLite 24h e automações de segurança | [README](04-docker-home-assistant-hub/README.md) · [Relatório](04-docker-home-assistant-hub/relatorio.md) · [Vídeo](04-docker-home-assistant-hub/video_demonstracao_com_audio.mp4) |

---

## Destaques Técnicos & Confiabilidade

* **Controle Bidirecional Sincronizado**: O acionamento pelo botão físico (**Node A**) ou pelo painel web/Lovelace mantém todos os dispositivos e interfaces em sincronia instantânea via mensagens retidas (`retain = true`, `QoS = 1`).
* **Monitoramento de Saúde em Duas Camadas**:
  * **Last Will and Testament (LWT)**: Desconexões abruptas (queda de energia ou perda de Wi-Fi) fazem o broker publicar `OFFLINE` imediatamente no tópico de disponibilidade.
  * **Heartbeat + Expiração**: Cada ESP32 publica telemetria JSON (`uptime_s`) a cada `30 s`, enquanto o Home Assistant aplica `expire_after: 90s` (tolerância de 3 ciclos).
* **Automações Orientadas a Eventos (`automations.yaml`)**:
  1. **Segurança Térmica**: Desligamento automático do refletor após `30 s` contínuos ligado.
  2. **Auditoria de Origem**: Notificação persistente quando o acionamento parte do botão físico (`gotham/dpgc/berg_caio/origem` = `BOTAO_ON`).
  3. **Alerta de Disponibilidade**: Notificação imediata caso qualquer nó ESP32 fique `offline` ou `unavailable`.

### Contrato MQTT Principal

| Tópico | QoS | Retain | Payloads | Função |
| :--- | :---: | :---: | :--- | :--- |
| `gotham/dpgc/berg_caio/batsignal` | `1` | `true` | `BAT_SIGNAL_ON` / `BAT_SIGNAL_OFF` | Comando e estado global do refletor. |
| `gotham/dpgc/berg_caio/origem` | `1` | `false` | `BOTAO_ON` | Identifica acionamento originado no botão físico. |
| `gotham/dpgc/berg_caio/availability/bat_button` | `1` | `true` | `ONLINE` / `OFFLINE` | Presença (LWT) do Node A (`Bat_botao`). |
| `gotham/dpgc/berg_caio/availability/bat_sinal` | `1` | `true` | `ONLINE` / `OFFLINE` | Presença (LWT) do Node B (`Bat_sinal`). |
| `gotham/dpgc/berg_caio/status` | `1` | `false` | `{"device": "...", "status": "ONLINE", "uptime_s": 120}` | Telemetria periódica de Heartbeat (30 s). |

---

## Stack Tecnológica

* **Borda & Firmware**: ESP32-S3, C (C99/C11), **ESP-IDF v5.x**, FreeRTOS, `esp-mqtt`, Wi-Fi Station.
* **Mensageria & Gateway**: Eclipse Mosquitto (MQTT 3.1.1/5.0 — QoS 1, Retain, LWT), Raspberry Pi OS (Debian Linux).
* **Web & Persistência**: Node.js, Express, Socket.IO, React, Vite, MySQL e SQLite (Home Assistant Recorder).
* **Infraestrutura & Automação**: Docker, Docker Compose e **Home Assistant Core** (Lovelace YAML + Automações).

---

## Estrutura do Repositório

```text
Gotham-IoT-Command-Hub/
├── 00-wokwi-hardware-simulation/       # Simulação de hardware e circuito na nuvem (Wokwi)
├── 01-esp32-mqtt-edge-communication/   # Especificação e contrato MQTT borda-a-borda (ESP32-S3)
├── 02-raspberry-pi-mqtt-gateway/       # Relatório técnico do Gateway Raspberry Pi + vídeo em bancada
├── 03-fullstack-iot-web-dashboard/     # Documentação da Central de Inteligência Web (React/Node/MySQL)
├── 04-docker-home-assistant-hub/
│   ├── docker-compose.yml              # Orquestração unificada: Eclipse Mosquitto + Home Assistant Core
│   ├── mosquitto/config/               # Configuração do broker MQTT (porta 1883)
│   ├── homeassistant/
│   │   ├── configuration.yaml          # Entidades MQTT (switch + binary_sensors com expire_after)
│   │   ├── automations.yaml            # Regras de auto-off (30s) e alertas críticos persistentes
│   │   └── ui-lovelace.yaml            # Dashboard tático com controles, gráficos 1h/24h e logbook
│   ├── relatorio.md                    # Relatório técnico completo com diagramas e resultados
│   └── video_demonstracao_com_audio.mp4
└── README.md
```

---

## Como Executar a Stack Final (Docker + Home Assistant)

### Pré-requisitos
* **Docker** e **Docker Compose** instalados.
* *(Opcional para testes em hardware real)* Placas **ESP32-S3** gravadas com o firmware do [Node A (`Bat_botao`)](https://github.com/caiodantass/Bat_botao) e [Node B (`Bat_sinal`)](https://github.com/RafaelBerg/Bat_sinal).

### Subindo os Serviços

```bash
# 1. Clone o repositório
git clone https://github.com/caiodantass/Gotham-IoT-Command-Hub.git
cd Gotham-IoT-Command-Hub/04-docker-home-assistant-hub

# 2. Suba o Broker MQTT (Mosquitto) e o Home Assistant Core
docker compose up -d

# 3. Verifique o status dos contêineres
docker compose ps
```

### Acesso e Integração
1. Acesse o **Home Assistant** em [http://localhost:8123](http://localhost:8123).
2. Configure a integração **MQTT** apontando para o broker `mosquitto` na porta `1883`.
3. O dashboard **Central de Comando de Gotham** (`ui-lovelace.yaml`), as entidades MQTT e as automações de segurança são carregados automaticamente.

> Para instruções detalhadas de gravação dos ESP32 e testes em bancada, consulte [04-docker-home-assistant-hub/README.md](04-docker-home-assistant-hub/README.md) e [caiodantass/Bat_botao](https://github.com/caiodantass/Bat_botao).

---

## Autores

**Caio Lívio Dantas**  
* Engenheiro de Software / Desenvolvedor de Firmware & Sistemas Embarcados  
* GitHub: [@caiodantass](https://github.com/caiodantass)  
* LinkedIn: [linkedin.com/in/caio-lívio](https://www.linkedin.com/in/caio-l%C3%ADvio/)

**Coautoria (Ecossistema IoT):**  
* **Rafael Berg Medeiros Miranda** — GitHub: [@RafaelBerg](https://github.com/RafaelBerg)
