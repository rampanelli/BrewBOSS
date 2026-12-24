# BrewBOSS

*User Operation Manual · Manual de Operação do Usuário*

[**Manual**](https://rampanelli.github.io/BrewBOSS/index.html) · [**Download**](https://github.com/rampanelli/BrewBOSS/blob/main/binaries) · [**Help &amp; Community**](https://beerschool.circle.so/c/forum-aberto/brewboss-command-the-brew-own-the-process)

---

## English

### Overview

BrewBOSS is a controller for electric brewing equipment. It manages heaters, pump and timers for a full brew day — mash, boil and post-boil — reporting temperatures and progress in real time.

**Three ways to operate:**
- **Web interface** — single page served by the device; full control from any browser.
- **LCD & 4 buttons** — full stand-alone operation, even with no network.
- **REST API** — optional, for integrations and scripts.

**What it can do:**
- Programmable **mash** steps, automatic **boil** with timed hop additions, and **post-boil** with temperature-triggered additions and final cooling.
- Fully **manual** mode (direct power) or **pre-programmed recipes**.
- **Recipe management** (create, edit, save, activate, delete, import). Compatible with BeerSmith / Brewfather.
- **Temperature CSV log** (one sample per minute with events) for detailed mash graphs.
- **Automatic power-loss recovery** — continues the brew where it stopped.
- **Safety system** — over-temperature and sensor-loss cut-off.
- **Online or offline** operation with 20×4 LCD status display.

**Hardware:** ESP8266 (Wemos), ESP32, ESP32-C3 and **ESP32-C5 Mini V1.0**. 100% compatible with BrewManiac / BrewUNO wiring.

### Latest release - v2.2.27m (RC7)

- **ESP8266 RAM and import reliability:** static RAM reduced from 46,748 B to 37,912 B (~28 KB free HEAP); recipe import/restore keeps sequential 500 ms blocks and retries transient HTTP 503 (Low memory) responses.
- **Web Flasher:** merged images for ESP8266 (ESP12E), ESP32-C3 and ESP32-C5 are available at [rampanelli.github.io/BrewBOSS/flasher](https://rampanelli.github.io/BrewBOSS/flasher/#flash).
- **Verified persistence:** configuration, backup, recipe and API token writes are verified before the interface reports success; on failure the previous file is preserved and the previous in-memory value is restored.
- **Thermal safety and autotune:** the over-temperature/sensor-loss gate also runs while paused or stopped; autotune requires a fresh main sensor, no active safety latch and valid target/power limits, and only applies heater output while tuning is valid.
- **NTP and backup restore:** `/rest/ntpsync` clamps GMT and restarts the full NTP cycle; restoring a backup reloads brew, Wi-Fi, NTP, API token, keypad and GPIO settings and requests a reboot when the GPIO/I2C mapping changes.
- **Web UI:** save errors in settings, keypad, GPIO, Wi-Fi and NTP now show the controller error message instead of a generic failure.

### Accessing the System

1. **Power on** the controller.
2. **Connect** to the BrewBOSS access point (Wi-Fi: `BrewBOSS`, password: `brewboss`, IP: `192.168.4.1`).
3. Open `http://192.168.4.1` in a browser.
4. **Login** — when the web interface opens, enter the system security password; initially it is also `brewboss`.

**Initial passwords:**
- **Wi-Fi `BrewBOSS` (AP mode):** `brewboss`.
- **Web interface / system security:** `brewboss` initially.
- To change the web interface password, go to **SETUP > SYSTEM > SECURITY**, enter the desired password in the **Login password** field and save.

**Access levels:** correct password = full access; IGNORE = read-only; wrong password = up to 10 attempts then read-only.

### Navigating the Interface

| Menu | Purpose |
|------|---------|
| **Dashboard** | Main screen — live temperatures, timer, control buttons |
| **Recipes** | Recipe library and mash/boil step editors |
| **Setup** | Settings, System (network, security, time, backup), About |
| **Mode** | Color theme switcher |
| **About** | Version and hardware info |

**Status bar:** Wi‑Fi indicator, NTP dot (green = synced), HEAP dot (free memory), UPTIME.

### Step-by-Step Operation

1. **Prepare** — Fill the kettle, place sensors, connect to the interface.
2. **Choose a recipe** — Recipes → pick one → **Activate**.
3. **Check settings** — Setup → Settings → confirm unit, boil temp/time, sensors.
4. **Start mash** — Dashboard → **Start**. System heats to first step target, runs timer.
5. **Follow along** — Watch gauges and Steps history. Release locked steps when they beep.
6. **Boil** — Auto-advances after last mash step. Heats to boil, runs timer, fires hop additions.
7. **Post-boil & cooling** — Monitors cooling, triggers temperature-based additions, then final cooling.
8. **Finish** — Buzzer signals end, screen shows total brew time.

### Control Buttons (Dashboard)

| Button | Action |
|--------|--------|
| **Start** | Begins the mash |
| **Pause / Resume** | Pauses and resumes |
| **Stop** | Stops everything |
| **Skip** | Skips current mash step |
| **Boil** | Starts boil directly |
| **Pump** | Toggles pump on/off |
| **Prime** | Automatic priming cycle |

### Operation Modes

- **Mash** — Runs mash steps; auto-advances to boil after the last step.
- **Boil** — Heats to boil temp, runs timer, fires timed additions. Can start independently.
- **Post-boil** — Heating off; monitors cooling, triggers temperature additions, then final cooling.
- **Manual** — Direct heater power (open loop). Target is informational only. Not saved for recovery.
- **Delay** — Scheduled start; LCD shows countdown, process begins automatically.

### Sounds (Buzzer)

| When | You hear |
|------|----------|
| Target temperature reached | Two long beeps |
| Mash step advances | Short–short–long |
| Boil starts / hop addition | Two short + two long |
| Step locked (needs action) | Two beeps every 15 s |
| Brew complete | Four long beeps |
| Safety triggered | Alarm pattern |

### Standalone Use — LCD & 4 Buttons

**20×4 Display:**
```
[w] BrewBOSS 00:14:32         ← Wi‑Fi icon + title + step timer
[H]  65.20>66   [W] 68% [P]   ← Main: current>target, power, PWM, pump
[S]  74.00>74   100%        M  ← Sparge: current>target, PWM, B/M/L flag
Add Citra 30g@15'              ← Last event message (or IP/AP)
```

**4 Buttons:**

| Press | 1 | 2 | 3 | 4 |
|-------|---|---|---|---|
| **Short** | Pump on/off | Power **−10%** | Power **+10%** | Pause / Resume |
| **Long** (~2 s) | **Prime** | Start manual / skip / unlock | Start **boil** | Start **mash** |
| **Very long** (~3 s) | — | Stop | Stop | Stop |

### Power-Loss Recovery

If power is lost during a brew, on restart the device pauses and shows "RECOVERED! RESUME?" on the LCD.
- Press **button 4 (short)** to resume.
- If the clock was synced, remaining time adjusts for downtime.
- Manual mode is **not** recovered.

### Firmware & Flashing

The binaries are published in the [binaries/](binaries/) folder. Each release contains **two files per controller**:

| File name pattern | What it is | Flash order |
|-------------------|-----------|-------------|
| `BrewBOSS_<version>_<board>.bin` | **Firmware** (the program) | **1st** |
| `BrewBOSS_<version>_<board>_fs.bin` | **Filesystem** (LittleFS — web UI + default configs) | **2nd** |

**How to identify the files:** the file ending in **`_fs`** is the **filesystem**; the file **without** the `_fs` suffix is the **firmware**. `<board>` identifies the controller: `esp12e` (Wemos D1 Mini / ESP8266), `esp32` (ESP32 WROOM-32) or `esp32c3` (ESP32-C3 Super Mini).

**How to update:** always flash **both** files, in two steps — the **firmware first**, then the **`_fs` (filesystem) second**. Replace `<version>` below with the downloaded version.

| Controller | Type | Offset |
|------------|------|--------|
| **Wemos** ESP8266 (ESP12E) | Firmware | `0x0` |
| | LittleFS (`_fs`) | `0x200000` |
| **ESP32** | Firmware | `0x10000` |
| | LittleFS (`_fs`) | `0x290000` |
| **ESP32-C3** | Firmware | `0x10000` |
| | LittleFS (`_fs`) | `0x290000` |

```bash
# Wemos / ESP8266 (ESP12E) — firmware first, then filesystem (_fs)
esptool.py --chip esp8266 --port COMx write_flash 0x0 BrewBOSS_<version>_esp12e.bin
esptool.py --chip esp8266 --port COMx write_flash 0x200000 BrewBOSS_<version>_esp12e_fs.bin

# ESP32 — firmware first, then filesystem (_fs)
esptool.py --chip esp32 --port COMx write_flash 0x10000 BrewBOSS_<version>_esp32.bin
esptool.py --chip esp32 --port COMx write_flash 0x290000 BrewBOSS_<version>_esp32_fs.bin

# ESP32-C3 — firmware first, then filesystem (_fs)
esptool.py --chip esp32c3 --port COMx write_flash 0x10000 BrewBOSS_<version>_esp32c3.bin
esptool.py --chip esp32c3 --port COMx write_flash 0x290000 BrewBOSS_<version>_esp32c3_fs.bin
```

### ESP32-C3 — blank chip / first flash

After `erase_flash`, flash all 5 files **one at a time**. The ESP32-C3 uses
**DIO** flash mode (many C3 modules have XMC flash that does NOT support QIO —
flashing in QIO leaves the board in a boot loop with the USB port flapping).
If you flash manually, add `--flash_mode dio`; the Web Flasher already applies
DIO automatically for the ESP32-C3.

```bash
# 1. Bootloader — HOLD the BOOT button on ESP32-C3 Super Mini for this command
esptool.py --chip esp32c3 --port COMx --baud 460800 --flash_mode dio write_flash 0x0000 BrewBOSS_<version>_esp32c3_bootloader.bin

# 2. Partition table
esptool.py --chip esp32c3 --port COMx --baud 460800 --flash_mode dio write_flash 0x8000 BrewBOSS_<version>_esp32c3_partitions.bin

# 3. Boot app
esptool.py --chip esp32c3 --port COMx --baud 460800 --flash_mode dio write_flash 0xe000 BrewBOSS_<version>_esp32c3_boot_app0.bin

# 4. Firmware
esptool.py --chip esp32c3 --port COMx --baud 460800 --flash_mode dio write_flash 0x10000 BrewBOSS_<version>_esp32c3.bin

# 5. Filesystem
esptool.py --chip esp32c3 --port COMx --baud 460800 --flash_mode dio write_flash 0x290000 BrewBOSS_<version>_esp32c3_fs.bin
```

### Troubleshooting

| Symptom | Likely cause & what to do |
|---------|--------------------------|
| Cannot open `192.168.4.1` | Ensure you're joined to `BrewBOSS` network. Use `http://192.168.4.1`. |
| Access point unstable | In MIXED mode trying to reach unavailable Wi‑Fi — waits 60 s then falls back to AP-only. |
| Temperature shows `---` | Sensor not detected/disconnected. Check wiring, reassign sensor in Settings. |
| Heaters won't turn on / SAFETY | Over-temperature or sensor loss. Let it cool / fix sensor. |
| Cannot make changes (read-only) | Tap "Read‑only — tap to login" badge and enter password. |
| Forgot the password | Re-flash the filesystem to reset to `brewboss`. |
| Wrong time on logs | Set NTP server and GMT offset in System. |
| Paused after power cut | Recovery feature. Press button 4 (short) to resume. |

### Best Practices

- Calibrate sensor **offsets** against a trusted thermometer before first brew.
- Run **Prime** and confirm flow before starting mash.
- Make a **Backup** (Export) after configuring the device.
- Keep area near heaters clear; never leave an active brew fully unattended.

### License

**Personal / non-commercial use only.** See the [LICENSE](LICENSE.md) file for the full terms.

---

## Português (BR)

### Visão Geral

O BrewBOSS é um controlador para equipamentos de brassagem elétrica. Gerencia aquecedores, bomba e temporizadores — mostura, fervura e pós‑fervura — informando temperaturas e progresso em tempo real.

**Três modos de operação:**
- **Interface web** — página única servida pelo dispositivo; controle total pelo navegador.
- **LCD e 4 botões** — operação autônoma completa, mesmo sem rede.
- **API REST** — opcional, para integrações e scripts.

**O que ele faz:**
- Passos programáveis de **mostura**, **fervura** automática com adições cronometradas, e **pós‑fervura** com adições por temperatura e resfriamento final.
- Modo totalmente **manual** (potência direta) ou por **receitas**.
- **Gerenciamento de receitas** (criar, editar, salvar, ativar, excluir, importar). Compatível com BeerSmith / Brewfather.
- **Log CSV** de temperatura (uma amostra por minuto com eventos) para gráficos detalhados.
- **Recuperação automática** após queda de energia.
- **Sistema de segurança** — corte por sobre‑temperatura e perda de sensor.
- Funcionamento **online ou offline** com display LCD 20×4.

**Hardware:** ESP8266 (Wemos), ESP32, ESP32-C3 e **ESP32-C5 Mini V1.0**. 100% compatível com a fiação BrewManiac / BrewUNO.

### Última versão - v2.2.27m (RC7)

- **RAM e confiabilidade da importação no ESP8266:** RAM estática reduzida de 46.748 B para 37.912 B (~28 KB de HEAP livre); importação/restauração de receitas mantém blocos sequenciais com pausa de 500 ms e repete respostas HTTP 503 transitórias (Low memory).
- **Web Flasher:** imagens mescladas para ESP8266 (ESP12E), ESP32-C3 e ESP32-C5 em [rampanelli.github.io/BrewBOSS/flasher](https://rampanelli.github.io/BrewBOSS/flasher/#flash).
- **Persistência verificada:** gravações de configuração, backup, receitas e token da API são conferidas antes de a interface responder sucesso; em falha, o arquivo anterior é preservado e o valor em memória é restaurado.
- **Segurança térmica e autotune:** o gate de sobre-temperatura/perda de sensor também roda em pausa ou parado; o autotune exige sensor principal fresco, sem latch de segurança e limites válidos de alvo/potência, e só aplica saída enquanto a sintonia é válida.
- **NTP e restauração de backup:** `/rest/ntpsync` limita o GMT e reinicia o ciclo completo do NTP; restaurar backup recarrega brew, Wi-Fi, NTP, token, teclado e GPIO e solicita reboot quando o mapa GPIO/I2C muda.
- **UI web:** erros de gravação em configurações, teclado, GPIO, Wi-Fi e NTP agora exibem a mensagem de erro do controlador em vez de falha genérica.

### Acessando o Sistema

1. **Ligue** o controlador.
2. **Conecte-se** ao ponto de acesso BrewBOSS (Wi-Fi: `BrewBOSS`, senha: `brewboss`, IP: `192.168.4.1`).
3. Abra `http://192.168.4.1` no navegador.
4. **Login** — ao abrir a interface web, informe a senha de segurança do sistema; inicialmente ela também é `brewboss`.

**Senhas iniciais:**
- **Wi-Fi `BrewBOSS` (modo AP):** `brewboss`.
- **Interface web / segurança do sistema:** inicialmente `brewboss`.
- Para alterar a senha de acesso da interface web, acesse **SETUP > SYSTEM > SECURITY**, informe a senha desejada no campo **Login password** e salve.

**Níveis de acesso:** senha correta = acesso total; IGNORE = somente leitura; senha errada = até 10 tentativas, depois somente leitura.

### Navegação

| Menu | Função |
|------|--------|
| **Dashboard** | Tela principal — temperaturas, temporizador, botões de controle |
| **Recipes** | Biblioteca de receitas e editores de mostura/fervura |
| **Setup** | Configurações, Sistema (rede, segurança, hora, backup), Sobre |
| **Mode** | Alterna o tema de cores |
| **About** | Versão e informações do hardware |

**Barra de status:** Wi‑Fi, NTP (verde = sincronizado), HEAP (memória livre), UPTIME.

### Operação Passo a Passo

1. **Prepare** — Encha a panela, posicione os sensores, conecte-se à interface.
2. **Escolha uma receita** — Recipes → selecione → **Active**.
3. **Verifique as configurações** — Setup → Settings → confirme unidade, temperaturas e sensores.
4. **Inicie a mostura** — Dashboard → **Start**. O sistema aquece ao alvo e executa o temporizador.
5. **Acompanhe** — Observe os medidores e o Steps history. Destrave passos travados.
6. **Fervura** — Avança automaticamente após a mostura. Aquece, executa temporizador, dispara adições.
7. **Pós‑fervura e resfriamento** — Monitora resfriamento, dispara adições por temperatura, depois resfriamento final.
8. **Finalize** — Buzzer sinaliza o fim, tela mostra o tempo total.

### Botões de Controle (Dashboard)

| Botão | Ação |
|-------|------|
| **Start** | Inicia a mostura |
| **Pause / Resume** | Pausa e retoma |
| **Stop** | Para tudo |
| **Skip** | Pula o passo de mostura atual |
| **Boil** | Inicia fervura diretamente |
| **Pump** | Liga/desliga a bomba |
| **Prime** | Ciclo de escorva automático |

### Modos de Operação

- **Mostura** — Executa passos de mostura; avança automaticamente para fervura.
- **Fervura** — Aquece até ferver, executa temporizador, dispara adições. Pode iniciar isoladamente.
- **Pós‑fervura** — Aquecimento desligado; monitora resfriamento e dispara adições por temperatura.
- **Manual** — Potência direta do aquecedor. Alvo é informativo. Não salvo para recuperação.
- **Delay** — Partida programada; LCD mostra contagem regressiva. Inicia automaticamente.

### Sons (Buzzer)

| Quando | Você ouve |
|--------|-----------|
| Temperatura alvo atingida | Dois bipes longos |
| Passo de mostura avança | Curto–curto–longo |
| Fervura inicia / adição de lúpulo | Dois curtos + dois longos |
| Passo travado (precisa de ação) | Dois bipes a cada 15 s |
| Brassagem concluída | Quatro bipes longos |
| Segurança acionada | Padrão de alarme |

### Uso Autônomo — LCD e 4 Botões

**Display 20×4:**
```
[w] BrewBOSS 00:14:32         ← Ícone Wi‑Fi + título + temporizador
[H]  65.20>66   [W] 68% [P]   ← Principal: atual>alvo, potência, PWM, bomba
[S]  74.00>74   100%        M  ← Sparge: atual>alvo, PWM, flag B/M/L
Add Citra 30g@15'              ← Última mensagem de evento (ou IP/AP)
```

**4 Botões:**

| Toque | 1 | 2 | 3 | 4 |
|-------|---|---|---|---|
| **Curto** | Bomba on/off | Potência **−10%** | Potência **+10%** | Pausar / Retomar |
| **Longo** (~2 s) | **Prime** (escorva) | Iniciar manual / pular / destravar | Iniciar **fervura** | Iniciar **mostura** |
| **Muito longo** (~3 s) | — | Parar | Parar | Parar |

### Recuperação Após Queda de Energia

Ao reiniciar após queda, o dispositivo pausa e mostra "RECOVERED! RESUME?" no LCD.
- Pressione **botão 4 (curto)** para retomar.
- Se o relógio estava sincronizado, o tempo restante é ajustado.
- Modo manual **não** é recuperado.

### Firmware e Gravação

Os binários são publicados na pasta [binaries/](binaries/). Cada release contém **dois arquivos por controlador**:

| Padrão do nome do arquivo | O que é | Ordem de gravação |
|---------------------------|---------|-------------------|
| `BrewBOSS_<versao>_<placa>.bin` | **Firmware** (o programa) | **1º** |
| `BrewBOSS_<versao>_<placa>_fs.bin` | **Filesystem** (LittleFS — interface web + configs padrão) | **2º** |

**Como identificar os arquivos:** o arquivo terminado em **`_fs`** é o **filesystem**; o arquivo **sem** o sufixo `_fs` é o **firmware**. `<placa>` identifica o controlador: `esp12e` (Wemos D1 Mini / ESP8266), `esp32` (ESP32 WROOM-32) ou `esp32c3` (ESP32-C3 Super Mini).

**Como atualizar:** grave sempre **os dois** arquivos, em duas etapas — o **firmware primeiro** e o **`_fs` (filesystem) em segundo**. Substitua `<versao>` abaixo pela versão baixada.

| Controlador | Tipo | Offset |
|-------------|------|--------|
| **Wemos** ESP8266 (ESP12E) | Firmware | `0x0` |
| | LittleFS (`_fs`) | `0x200000` |
| **ESP32** | Firmware | `0x10000` |
| | LittleFS (`_fs`) | `0x290000` |
| **ESP32-C3** | Firmware | `0x10000` |
| | LittleFS (`_fs`) | `0x290000` |

```bash
# Wemos / ESP8266 (ESP12E) — firmware primeiro, depois o filesystem (_fs)
esptool.py --chip esp8266 --port COMx write_flash 0x0 BrewBOSS_<versao>_esp12e.bin
esptool.py --chip esp8266 --port COMx write_flash 0x200000 BrewBOSS_<versao>_esp12e_fs.bin

# ESP32 — firmware primeiro, depois o filesystem (_fs)
esptool.py --chip esp32 --port COMx write_flash 0x10000 BrewBOSS_<versao>_esp32.bin
esptool.py --chip esp32 --port COMx write_flash 0x290000 BrewBOSS_<versao>_esp32_fs.bin

# ESP32-C3 — firmware primeiro, depois o filesystem (_fs)
esptool.py --chip esp32c3 --port COMx write_flash 0x10000 BrewBOSS_<versao>_esp32c3.bin
esptool.py --chip esp32c3 --port COMx write_flash 0x290000 BrewBOSS_<versao>_esp32c3_fs.bin
```

### ESP32-C3 — chip zerado / primeira gravação

Após `erase_flash`, grave todos os 5 arquivos **um de cada vez**. A ESP32-C3
usa modo de flash **DIO** (muitos módulos C3 têm flash XMC que NÃO suporta QIO —
gravar em QIO deixa a placa em boot loop com a porta USB piscando). Se gravar
manualmente, adicione `--flash_mode dio`; o Web Flasher já aplica DIO
automaticamente para a ESP32-C3.

```bash
# 1. Bootloader — SEGURE o botão BOOT na ESP32-C3 Super Mini para este comando
esptool.py --chip esp32c3 --port COMx --baud 460800 --flash_mode dio write_flash 0x0000 BrewBOSS_<versao>_esp32c3_bootloader.bin

# 2. Tabela de partições
esptool.py --chip esp32c3 --port COMx --baud 460800 --flash_mode dio write_flash 0x8000 BrewBOSS_<versao>_esp32c3_partitions.bin

# 3. Boot app
esptool.py --chip esp32c3 --port COMx --baud 460800 --flash_mode dio write_flash 0xe000 BrewBOSS_<versao>_esp32c3_boot_app0.bin

# 4. Firmware
esptool.py --chip esp32c3 --port COMx --baud 460800 --flash_mode dio write_flash 0x10000 BrewBOSS_<versao>_esp32c3.bin

# 5. Filesystem
esptool.py --chip esp32c3 --port COMx --baud 460800 --flash_mode dio write_flash 0x290000 BrewBOSS_<versao>_esp32c3_fs.bin
```

### Solução de Problemas

| Sintoma | Causa provável e o que fazer |
|---------|------------------------------|
| Não abre `192.168.4.1` | Verifique se está conectado à rede `BrewBOSS`. Digite `http://192.168.4.1`. |
| Ponto de acesso instável | No modo MIXED tentando acessar Wi‑Fi inacessível — aguarda 60 s e estabiliza em AP‑only. |
| Temperatura mostra `---` | Sensor não detectado/desconectado. Verifique fiação e reatribua em Settings. |
| Aquecedores não ligam / SAFETY | Sobre‑temperatura ou perda de sensor. Deixe esfriar / corrija o sensor. |
| Não consegue alterar (somente leitura) | Toque no selo "Read‑only — tap to login" e informe a senha. |
| Esqueceu a senha | Regrave o sistema de arquivos para redefinir para `brewboss`. |
| Hora errada nos logs | Defina servidor NTP e fuso GMT em System. |
| Pausado após queda de energia | Recurso de recuperação. Pressione botão 4 (curto) para retomar. |

### Boas Práticas

- Calibre os **offsets** dos sensores com um termômetro de confiança antes da primeira brassagem.
- Execute o **Prime** e confira o fluxo antes de iniciar a mostura.
- Faça um **Backup** (Export) após configurar o dispositivo.
- Mantenha a área próxima aos aquecedores livre; nunca deixe uma brassagem ativa sem supervisão.

### Pinout Reference

The pin mappings below are published hoping the community designs **dedicated PCBs** — especially for the **ESP32-C3 Super Mini** and other ESP32 boards offering **more memory, faster processing and extra I/O** than the classic ESP8266.

**ESP32-C3 Super Mini** (GPIO4&#8594;GPIO0 on pins 4-8):

| Pin | Board   | Function               |
|-----|---------|------------------------|
| 01  | 5V      | Power                  |
| 02  | GND     | Ground                 |
| 03  | 3V3     | Logic power            |
| 04  | GPIO4   | BUZZER                 |
| 05  | GPIO3   | KEYPAD / BTN4 / START  |
| 06  | GPIO2   | KEYPAD / BTN3 / BOIL   |
| 07  | GPIO1   | KEYPAD / BTN2 / MANUAL |
| 08  | GPIO0   | KEYPAD / BTN1 / PUMP   |
| 09  | GPIO5   | MASH Heater            |
| 10  | GPIO6   | SPARGE Heater          |
| 11  | GPIO7   | BOIL Heater            |
| 12  | GPIO8   | LCD / SDA              |
| 13  | GPIO9   | LCD / SCL              |
| 14  | GPIO10  | PUMP (active-low)      |
| 15  | GPIO20  | DS18B20 (OneWire)      |
| 16  | GPIO21  | AVAILABLE              |

C3: keypad direct GPIO (no PCF8574). Pump active-low. LCD `0x27`.

**ESP8266 (Wemos D1 Mini):**

| Pin | Board       | Function                         |
|-----|-------------|----------------------------------|
| 01  | RST         | Reset                            |
| 02  | A0 (ADC0)   | Analog input (available)         |
| 03  | D0 / GPIO16 | BUZZER                           |
| 04  | D5 / GPIO14 | PUMP                             |
| 05  | D6 / GPIO12 | DS18B20 (OneWire)                |
| 06  | D7 / GPIO13 | SPARGE Heater                    |
| 07  | D8 / GPIO15 | MASH Heater                      |
| 08  | 3V3         | Logic power                      |
| 09  | TX / GPIO1  | Serial TX (debug)                |
| 10  | RX / GPIO3  | Serial RX (debug)                |
| 11  | D1 / GPIO5  | I2C SCL (LCD + PCF8574 keypad)   |
| 12  | D2 / GPIO4  | I2C SDA (LCD + PCF8574 keypad)   |
| 13  | D3 / GPIO0  | Flash button (boot strap)        |
| 14  | D4 / GPIO2  | BOIL Heater (built-in LED)       |
| 15  | GND         | Ground                           |
| 16  | 5V          | Power                            |

ESP8266: PCF8574 at `0x38`. LCD `0x27`. GPIO15 needs ext pull-down. GPIO16 **no PWM**.

### Licença

**Uso pessoal / não comercial apenas.** Consulte o arquivo [LICENSE](LICENSE.md) para os termos completos.
