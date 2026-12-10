# PickUp DJ — XDJ-RR Edition

  

Console de DJ desktop para Windows inspirada na **Pioneer DJ XDJ-RR**, construída com Electron, React, TypeScript e Web Audio API.

  

## Recursos

  

- **2 Decks completos (Deck A & Deck B)** com Jog Wheels metálicos (scratch em modo Vinyl e pitch-bend no anel externo), tempo fader (`±6%`, `±10%`, `±16%`, `WIDE`), Beat Sync, Master Tempo, Quantize e Slip Mode.

- **Tela superior de 7"** com waveforms RGB de 3 bandas em tempo real, overview clicável, medidor de fase, HUD completo de BPM/Key/Tempo e modo **BROWSE** para carregar faixas.

- **Performance Pads (4 modos x 4 pads por deck)**: `HOT CUE`, `BEAT LOOP`, `SLIP LOOP` e `BEAT JUMP`.

- **Mixer DJM de 2 canais**: Trim, EQ de 3 bandas com kill, Sound Color FX (`FILTER`, `DUB ECHO`, `PITCH`, `NOISE`), Beat FX sincronizado ao BPM (`ECHO`, `REVERB`, `FLANGER`, `FILTER`), medidores VU em LED, pré-escuta em fone (CUE) e Crossfader com curvas `SMOOTH`, `SHARP` e `THRU`.

- **Faixas demo integradas** (sintetizadas via áudio em tempo real) + importação de arquivos locais (`.mp3`, `.wav`, `.ogg`, `.flac`, `.m4a`) via botão **+ AUDIO** ou arrastar e soltar (drag & drop).

  

## Como Executar

  

> **Windows (PowerShell):** utilize `npm.cmd` caso a ExecutionPolicy bloqueie scripts `.ps1`.

  

1. **Instalar dependências:**

   ```powershell

   npm.cmd install

   ```

2. **Abrir o aplicativo Desktop (Windows / Electron):**

   - Dê duplo clique em `start-dj.bat`, **ou** execute:

   ```powershell

   npm.cmd run electron:start

   ```

3. **Modo desenvolvimento (Vite + Electron com hot reload):**

   ```powershell

   npm.cmd run electron:dev

   ```

4. **Apenas navegador (Vite):**

   ```powershell

   npm.cmd run dev

   ```

5. **Rodar testes automatizados:**

   ```powershell

   npm.cmd test

   ```

  

## Atalhos de Teclado

  

| Tecla | Ação |

| --- | --- |

| `Espaço` | Play / Pause — Deck A |

| `Q` | Cue (segurar para pré-escuta) — Deck A |

| `Enter` | Play / Pause — Deck B |

| `P` | Cue (segurar para pré-escuta) — Deck B |

| `1`, `2`, `3`, `4` | Performance Pads 1–4 — Deck A (`Shift` + tecla apaga Hot Cue) |

| `7`, `8`, `9`, `0` | Performance Pads 1–4 — Deck B (`Shift` + tecla apaga Hot Cue) |

| `←` / `→` | Move o Crossfader para a esquerda (Deck A) ou direita (Deck B) |

  

## Dicas de Uso

  

- **Knobs rotativos:** clique e arraste verticalmente para ajustar, use a rodinha do mouse para ajuste fino ou **duplo clique** para resetar ao valor padrão.

- **Importar músicas:** clique em `+ AUDIO` na tela superior ou arraste seus arquivos `.mp3`/`.wav`/`.flac`/`.ogg`/`.m4a` diretamente para a janela.
