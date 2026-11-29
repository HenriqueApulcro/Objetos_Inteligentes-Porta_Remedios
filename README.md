# Porta-Remédios Inteligente

Protótipo de porta-remédios com **ESP32** que sinaliza o horário de cada dose, libera o compartimento correto
e informa, via **MQTT**, se a dose foi retirada ou perdida. Projeto da disciplina *Objetos Inteligentes Conectados*
(Universidade Presbiteriana Mackenzie), relacionado ao ODS 3 (Saúde e Bem-Estar).

**Autores:** Fernando de Assis Ferreira, Henrique Apulcro do Nascimento, Murilo Dextro Comelli
**Orientador:** Wallace Rodrigues de Santana

> Vídeo de demonstração: `[COLE AQUI O LINK NÃO LISTADO DO YOUTUBE]`
> Artigo: `[COLE AQUI O LINK/ARQUIVO DO ARTIGO, SE HOUVER]`

## Como funciona

1. O **RTC DS3231** mantém a data e a hora (ajustadas por NTP quando há Wi-Fi). Cada um dos 7 compartimentos tem um horário de dose.
2. No horário programado, o ESP32 **abre a aba** do compartimento (servo SG90 via PCA9685), **acende o LED** do compartimento
   e liga o **buzzer** com bipes intermitentes.
3. O **sensor reed** do compartimento detecta a retirada da dose. Se isso ocorrer dentro da janela de tolerância
   (padrão: 30 minutos), o sistema fecha a aba, apaga LED/buzzer e publica `"tomada"`.
4. Se a janela terminar sem retirada, o sistema fecha a aba e publica `"perdida"`.
5. Um cliente MQTT (cuidador/familiar) assina o tópico de eventos e acompanha as doses. Também pode **enviar comandos**
   (abrir/fechar aba, ligar/desligar LED e buzzer) pelo tópico de comandos.

Se o Wi-Fi ou o broker cair, os eventos ficam numa fila (até 20) e são reenviados quando a conexão volta.

## Hardware

ESP32 DevKit, RTC DS3231, driver PWM PCA9685, 7 servos SG90, 7 sensores reed (simulados por botões no Wokwi),
7 LEDs com resistor de 220 Ω, buzzer ativo 5 V, fonte 5 V. Detalhes de hardware e esquema elétrico: ver pasta `docs/`
(`hardware.md`) e o artigo.

### Pinagem (conforme o código)

| Função | Pinos |
|---|---|
| I2C (DS3231 e PCA9685) | SDA = GPIO 21, SCL = GPIO 22 |
| Sensores reed 1 a 7 | GPIO 4, 16, 17, 18, 19, 23, 25 (INPUT_PULLUP) |
| LEDs 1 a 7 | GPIO 13, 5, 14, 27, 26, 33, 32 |
| Buzzer | GPIO 15 |
| Servos 1 a 7 | Canais 0 a 6 do PCA9685 (endereço 0x40) |

## Comunicação MQTT

Broker público HiveMQ: `broker.hivemq.com`, porta `1883` (TCP, sem TLS). Como o broker é público, **troque `grupo1` por um nome único**
nos tópicos do código e não envie dados pessoais.

| Tópico | Direção | Conteúdo |
|---|---|---|
| `portaremedios/grupo1/evento` | ESP32 → broker | `{"comp":3,"evento":"tomada","ts":"2026-10-09T08:00:12"}` (`tomada` ou `perdida`) |
| `portaremedios/grupo1/status` | ESP32 → broker | `online` / `offline` (Last Will, retido) |
| `portaremedios/grupo1/comando` | broker → ESP32 | `{"comp":1,"acao":"abrir"}` |
| `portaremedios/grupo1/ack` | ESP32 → broker | `{"comp":1,"acao":"abrir","ok":true}` |
| `portaremedios/grupo1/medicao` | ESP32 → broker | `{"n":1,"item":"servo_C1","ms":123.4}` |

Ações de comando: `abrir`, `fechar`, `led_on`, `led_off`, `buzzer_on`, `buzzer_off`. O campo `comp` vai de 1 a 7.

## Como reproduzir (simulador Wokwi)

1. Crie um projeto **ESP32** em https://wokwi.com e monte o circuito conforme o esquema do artigo
   (ou importe `wokwi/diagram.json`, se estiver no repositório).
2. Substitua o `sketch.ino` pelo conteúdo de `src/porta_remedios/porta_remedios.ino`.
3. Substitua o `libraries.txt` pelo arquivo deste repositório.
4. Em `SIMULACAO_WOKWI` mantenha `true` (os botões simulam o reed: pressionar = dose retirada).
5. Para testar rápido, mantenha `MODO_TESTE = true`: a dose 1 dispara 2 minutos e a dose 2, 4 minutos depois de ligar, com janela de 1 minuto. Para uso normal, coloque `false`.
6. Clique em **Play**. No Serial Monitor aparecem "RTC ajustado por NTP" e "MQTT conectado".
7. Abra o [HiveMQ Web Client](https://www.hivemq.com/demos/websocket-client/), conecte e assine `portaremedios/grupo1/#`.
8. No horário programado, o LED acende, o buzzer toca e a aba abre. Pressione o botão do compartimento: chega `"tomada"`.
   Sem pressionar, depois da janela chega `"perdida"`.
9. Para enviar um comando, publique no tópico `portaremedios/grupo1/comando` a mensagem `{"comp":1,"acao":"abrir"}`.

### Medição de tempos de resposta

No Serial Monitor, digite `a` (atuadores) ou `s` (sensores). O procedimento está em [`docs/MEDICOES.md`](docs/MEDICOES.md).

### Hardware real

Altere `SIMULACAO_WOKWI` para `false` (o reed fecha o contato com o ímã na tampa; a retirada é nível HIGH), use fonte externa
de 5 V para os servos, GND comum, capacitor de 470 µF no PCA9685 e transistor NPN para o buzzer.

## Estrutura do repositório

```
README.md
libraries.txt
src/porta_remedios/porta_remedios.ino   firmware
docs/CODIGO.md                          documentação do código
docs/MEDICOES.md                        procedimento e resultados das medições
```

## Limitações conhecidas

- O broker público não tem autenticação nem criptografia; em uso real, usar broker próprio com TLS e usuário/senha.
- Nesta versão, os horários das doses estão fixos no código (não são configurados por MQTT).
- O reed foi validado apenas no simulador (botão). A lógica para reed real está prevista, mas não foi testada em bancada.
- Este projeto é de apoio à rotina e **não substitui** a orientação de profissionais de saúde.
