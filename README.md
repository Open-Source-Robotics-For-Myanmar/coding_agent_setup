<div align="center">

# $\color{#00c853}{\text{Coding Agent Local Setup — llama.cpp + Coding Agents}}$

**Local coding agent workflow for building, editing, and testing ROS 2 packages on a 12 GB GPU.**

![OS](https://img.shields.io/badge/OS-Ubuntu%2022.04-E95420?logo=ubuntu&logoColor=white)
![GPU](https://img.shields.io/badge/GPU-RTX%203060%2012GB-76B900?logo=nvidia&logoColor=white)
![Backend](https://img.shields.io/badge/Backend-llama.cpp%20CUDA%2013-lightgrey)
![Clients](https://img.shields.io/badge/Clients-VS%20Code%20Copilot%20%7C%20OpenCode-blueviolet)
![License](https://img.shields.io/badge/License-Apache--2.0-blue)

[Features](#features) · [Architecture](#architecture) · [Quick Start](#quick-start) · [Models](#models) · [Benchmarks](#benchmarks) · [Docs](#documentation)

</div>

> [!NOTE]
> 100% local, zero cloud API. `Ubuntu 22.04` (`i7-11700` · `RTX 3060 12 GB` · `64 GB RAM`) ပေါ်တွင် `26B–35B` MoE coding model များကို `llama.cpp` ဖြင့် run ပြီး **VS Code Copilot** နှင့် **OpenCode** တို့မှ ချိတ်ဆက်အသုံးပြုရန် ဖြစ်သည်။

<div align="center">
  <a href="./assets/server.png"><img src="./assets/server.png" alt="llama-server running" width="100%" /></a>
  <br />
  <sub><code>llama-server</code> — <code>~35–42 tok/s</code> prompt eval · <code>~13.2 tok/s</code> generation · LCP slot cache reuse</sub>
</div>

<a id="features"></a>
## $\color{red}{\text{Key Features}}$

- **Hybrid GPU + RAM Offload** — `-cmoe --moe-cache-mib auto` ဖြင့် `12 GB` VRAM ပေါ်တွင် `256K` context အထိ run နိုင်သည်။
- **3 Pre-Tuned Coding Models** — `Inkling 2 Mini`, `Qwen3.6-35B-A3B`, `Qwen3-Coder-30B-A3B` တို့အတွက် sampling, KV cache နှင့် vision config များ ပါဝင်သည်။
- **GUI Apps** — Server runner၊ Copilot/OpenCode config GUI များနှင့် OpenCode Desktop ကို သုံးနိုင်သည်။ Client config GUI များတွင် live `/slots` token meter ပါသည်။
- **Zero System Pollution** — System CUDA မပြောင်းဘဲ local CUDA 13 libraries (`LD_LIBRARY_PATH`) ဖြင့်သာ အလုပ်လုပ်သည်။

<details>
<summary><b>GUI Apps Preview (Server · VS Code Copilot · OpenCode)</b></summary>
<br />
<table>
  <tr>
    <th width="33.3%">01 Server Runner</th>
    <th width="33.3%">02 Copilot Config</th>
    <th width="33.3%">03 OpenCode Config</th>
  </tr>
  <tr>
    <td align="center">
      <a href="./01_server_app/assets/gui_app.png"><img src="./01_server_app/assets/gui_app.png" alt="Server GUI" width="100%" /></a>
      <br />
      <sub>Model picker · KV/Ctx · Live logs</sub>
    </td>
    <td align="center">
      <a href="./02_copilot_client_app/assets/client_app.png"><img src="./02_copilot_client_app/assets/client_app.png" alt="Copilot Config GUI" width="100%" /></a>
      <br />
      <sub><code>chatLanguageModels.json</code> · <code>/slots</code> bar</sub>
    </td>
    <td align="center">
      <a href="./03_opencode_client_app/assets/client_app.png"><img src="./03_opencode_client_app/assets/client_app.png" alt="OpenCode Config GUI" width="100%" /></a>
      <br />
      <sub><code>opencode.jsonc</code> merge · <code>/slots</code> bar</sub>
    </td>
  </tr>
</table>
</details>

<a id="architecture"></a>
## $\color{red}{\text{Architecture}}$

```mermaid
flowchart TB
    Models["GGUF Models: inkling-2-mini · qwen3.6-35b-a3b · qwen3-coder-30b-a3b"]
    Server["llama-server (--host 0.0.0.0 --port 8081)"]
    ServerGUI["01_server_app (Tkinter Server Runner)"]

    Copilot["VS Code Copilot Chat (chatLanguageModels.json)"]
    OpenCodeDesktop["OpenCode Desktop GUI"]
    OpenCodeCLI["OpenCode CLI"]
    CopilotGUI["02_copilot_client_app (Config + /slots Monitor)"]
    OpenCodeGUI["03_opencode_client_app (JSONC Merge + /slots Monitor)"]

    Models -->|"RTX 3060 12GB + 64GB RAM (-cmoe)"| Server
    ServerGUI -.->|"Start / Stop / Env"| Server

    Server -->|"OpenAI /v1/chat/completions"| Copilot
    Server -->|"OpenAI /v1/chat/completions"| OpenCodeDesktop
    Server -->|"OpenAI /v1/chat/completions"| OpenCodeCLI
    Server -.->|"/v1/models & /slots"| CopilotGUI
    Server -.->|"/v1/models & /slots"| OpenCodeGUI

    CopilotGUI -.->|"Save config"| Copilot
    OpenCodeGUI -.->|"Merge shared config"| OpenCodeDesktop
    OpenCodeGUI -.->|"Merge shared config"| OpenCodeCLI

    classDef modelStyle fill:#4e342e,stroke:#ffb74d,stroke-width:2px,color:#fff8e1
    classDef serverStyle fill:#1b5e20,stroke:#66bb6a,stroke-width:2px,color:#e8f5e9
    classDef copilotStyle fill:#0d47a1,stroke:#64b5f6,stroke-width:2px,color:#e3f2fd
    classDef opencodeStyle fill:#4a148c,stroke:#ce93d8,stroke-width:2px,color:#f3e5f5
    classDef guiStyle fill:#263238,stroke:#80cbc4,stroke-width:1.5px,color:#eceff1

    class Models modelStyle
    class Server serverStyle
    class Copilot copilotStyle
    class OpenCodeDesktop,OpenCodeCLI opencodeStyle
    class ServerGUI,CopilotGUI,OpenCodeGUI guiStyle
```

| Module | Role | Target / Config | Guide |
|---|---|---|---|
| **Server** | `llama.cpp` + CUDA 13 setup, CLI commands, Tkinter GUI | `llama-server` (`:8081`) | [`01_server_app/README.md`](./01_server_app/README.md) |
| **Copilot** | Custom Endpoint (BYOK) setup & monitor GUI | `chatLanguageModels.json` | [`02_copilot_client_app/README.md`](./02_copilot_client_app/README.md) |
| **OpenCode** | Desktop GUI and CLI setup, shared JSONC config GUI & monitor | `opencode.jsonc` | [`03_opencode_client_app/README.md`](./03_opencode_client_app/README.md) |

<a id="quick-start"></a>
## $\color{red}{\text{Quick Start}}$

**Prerequisites**: `Ubuntu 22.04` · `NVIDIA Driver` (CUDA 13.0) · `~66 GB` free disk · `python3-venv` · `python3-tk`

### $\color{cyan}{\text{Step 1 — Server Setup and Start}}$

[`01_server_app/README.md`](./01_server_app/README.md) အတိုင်း `llama.cpp`, local CUDA 13 libs နှင့် model GGUF များ ထည့်ပြီး run ပါ:

```bash
cd 01_server_app
./setup_env.sh   # ပထမအကြိမ်သာ
./run.sh         # GUI ဖွင့် → Model ရွေး → ▶ Start
```

### $\color{cyan}{\text{Step 2 — Verify Endpoint}}$

```bash
curl http://192.168.1.34:8081/v1/models
```

### $\color{cyan}{\text{Step 3 — Connect a Coding Client}}$

OpenCode GUI နဲ့ CLI နှစ်ခုလုံးက `~/.config/opencode/opencode.jsonc` ကိုမျှဝေသုံးသည်။

| Client | Workflow | Setup Guide |
|---|---|---|
| **OpenCode Desktop (GUI)** | Desktop မှ project ဖွင့်ပြီး `llama-cpp/<model-id>` ကိုသုံးရန် | [လမ်းညွှန်](./03_opencode_client_app/README.md) — install အပိုင်း ၂၊ config အပိုင်း ၄ သို့ ၅ |
| **OpenCode CLI** | Project folder ထဲက `opencode` ကို run ရန် | [လမ်းညွှန်](./03_opencode_client_app/README.md) — install အပိုင်း ၃၊ config အပိုင်း ၄ သို့ ၅ |
| **VS Code Copilot** | IDE ရဲ့ `Ask` / `Agent` mode မှာ code edit လုပ်ရန် | [လမ်းညွှန်](./02_copilot_client_app/README.md) |

<a id="models"></a>
## $\color{red}{\text{Supported Models (12 GB VRAM)}}$

> [!IMPORTANT]
> `llama-server` တစ်ကြိမ်လျှင် **model တစ်ခုသာ** run နိုင်သည်။ Client config ရှိ `id` / `modelID` သည် server `--alias` နှင့် တိတိကျကျ တူရမည်။

| Model | Total / Active | Default Quant | Default KV | Vision | Best For |
|---|---|---|---|---|---|
| **Inkling 2 Mini** | 26.2B / 3.4B | `UD-Q4_K_XL` (17.6 GB) | `q8_0` | ✅ | Multi-file repo edits (SWE-bench 79.2%) |
| **Qwen3.6-35B-A3B** | 35B / ~3B (MoE) | `UD-IQ3_S` (13.7 GB) | `q8_0` | ✅ | Fast tool calling, thinking toggle |
| **Qwen3-Coder-30B-A3B** | 30.5B / 3.3B (MoE) | `UD-Q3_K_XL` (13.8 GB) | `q4_0` | ❌ | `rclcpp` / `rclpy` / CMake syntax တိကျမှု |

> [!TIP]
> - **`--jinja` & `--n-predict -1`**: Tool calling နှင့် thinking output လမ်းခုလတ် မရပ်စေရန် မဖြစ်မနေ လိုသည်။
> - **Qwen3-Coder (`-ctk q4_0 -ctv q4_0`)**: Layer 48 လုံး full attention ဖြစ်လို့ `256K` ကို `12 GB` VRAM ထဲ ဆံ့စေရန် သုံးသည်။
> - **Context Budget**: `maxInputTokens + maxOutputTokens <= 262144` (server `--ctx-size`)။ GUI နှင့် CLI server ကို တစ်ချိန်တည်း run မလုပ်ပါနှင့်။

<a id="benchmarks"></a>
## $\color{red}{\text{ROS 2 Benchmarks}}$

ROS 2 `turtlesim` task များကို local `RTX 3060 12 GB` server ပေါ်တွင် စမ်းသပ်ထားသော ရလဒ်များ:

| Client | Model | Tasks | Total Duration | Performance Log |
|---|---|---:|---|---|
| **OpenCode** | **Qwen3.6-35B-A3B** | 4 | **2 mins 55 secs** | [`opencode/2_Qwen3.6_35B_A3B`](./.output_analysis/opencode_output_analysis/2_Qwen3.6_35B_A3B_performance.md) |
| **OpenCode** | Qwen3-Coder-30B-A3B | 5 | 6 mins 49 secs | [`opencode/3_Qwen3_Coder_30B_A3B`](./.output_analysis/opencode_output_analysis/3_Qwen3_Coder_30B_A3B_performance.md) |
| **OpenCode** | Inkling 2 Mini | 6 | 50 mins 7 secs | [`opencode/1_inkling_2_mini`](./.output_analysis/opencode_output_analysis/1_inkling_2_mini_performance.md) |
| **VS Code Copilot** | **Qwen3.6-35B-A3B** | 3 | **6 mins 20 secs** | [`copilot/2_Qwen3.6_35B_A3B`](./.output_analysis/copilot_output_analysis/2_Qwen3.6_35B_A3B_performance.md) |
| **VS Code Copilot** | Qwen3-Coder-30B-A3B | 3 | 13 mins 16 secs | [`copilot/3_Qwen3_Coder_30B_A3B`](./.output_analysis/copilot_output_analysis/3_Qwen3_Coder_30B_A3B_performance.md) |
| **VS Code Copilot** | Inkling 2 Mini | 6 | 57 mins | [`copilot/1_inkling_2_mini`](./.output_analysis/copilot_output_analysis/1_inkling_2_mini_performance.md) |

<table>
  <tr>
    <th width="50%">OpenCode · Qwen3.6-35B-A3B</th>
    <th width="50%">VS Code Copilot · Inkling 2 Mini</th>
  </tr>
  <tr>
    <td align="center">
      <a href="./assets/opencode.png"><img src="./assets/opencode.png" alt="OpenCode session" width="100%" /></a>
      <br />
      <sub><code>turtlesim_circle</code> ROS 2 package build &amp; node check (<code>38.9 tok/s</code> · <code>2m 13s</code>)</sub>
    </td>
    <td align="center">
      <a href="./assets/copilot.png"><img src="./assets/copilot.png" alt="VS Code Copilot session" width="100%" /></a>
      <br />
      <sub>Agent mode (<code>Inkling 2 Mini · 131K</code>) ဖြင့် repository ဖတ်နေပုံ</sub>
    </td>
  </tr>
</table>

<a id="documentation"></a>
## $\color{red}{\text{Documentation}}$

| Topic | Description | File |
|---|---|---|
| **Hardware Specs** | CPU, GPU VRAM (`12 GB`), RAM (`64 GB`) နှင့် hosting သုံးသပ်ချက် | [`To_Learn/desktop_specs.md`](./To_Learn/desktop_specs.md) |
| **Recommended Models** | 12 GB VRAM အတွက် model ၅ ခု speed/quality နှိုင်းယှဉ်ချက် | [`To_Learn/99_recommended_models.md`](./To_Learn/99_recommended_models.md) |
| **Server Parameters** | `llama-server` CLI flags နှင့် KV cache ရှင်းလင်းချက် | [`To_Learn/88_server_setup_params.md`](./To_Learn/88_server_setup_params.md) |
| **Context Size Tests** | Inkling 2 Mini `128K` မှ `1M` context & KV quant benchmarks | [`To_Learn/01_inkling_2_mini_context_size_test.md`](./To_Learn/01_inkling_2_mini_context_size_test.md) |
| **Q&A** | Hybrid VRAM+RAM, `f16`/`q8_0`/`q4_0` KV cache နှင့် cloud GPU options | [`Question_&_Answer/01_QA_for_inkling_2_mini.md`](./Question_&_Answer/01_QA_for_inkling_2_mini.md) |

## $\color{red}{\text{References}}$

- [01 — Local Server Setup & GUI](./01_server_app/README.md) · [02 — VS Code Copilot](./02_copilot_client_app/README.md) · [03 — OpenCode GUI and CLI](./03_opencode_client_app/README.md)
- [Unsloth GGUF Models](https://huggingface.co/unsloth) · [llama.cpp](https://github.com/ggml-org/llama.cpp) · [OpenCode Desktop](https://opencode.ai/desktop) · [OpenCode Config Docs](https://opencode.ai/docs/config/)
