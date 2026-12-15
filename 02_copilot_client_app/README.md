# $\color{#00c853}{\text{VS Code Copilot ချိတ်ဆက်ခြင်း}}$

Local `llama.cpp` server (`192.168.1.34:8081`) ကို VS Code Copilot `chatLanguageModels.json` နှင့် ချိတ်ရန်ဖြစ်သည်။

![VS Code Copilot Client Config](./assets/client_app.png)

## $\color{red}{\text{၁။ Server စစ်ရန်}}$

[01_server_app/README.md](../01_server_app/README.md) အတိုင်း server run ပြီး စစ်ပါ:

```bash
curl http://192.168.1.34:8081/v1/models
```

## $\color{red}{\text{၂။ GUI ဖြင့် ချိတ်ရန်}}$

`~/.config/Code/User/chatLanguageModels.json` ကို GUI မှ တိုက်ရိုက်သိမ်းပေးသည်။

```bash
# Tkinter မရှိလျှင်: sudo apt install python3-tk
cd 02_copilot_client_app
./setup_env.sh   # ပထမအကြိမ်သာ
./run.sh --check # config နှင့် server စစ်ရန်
./run.sh         # GUI ဖွင့်ရန်
```

- Model / Context (`256K`) / Max Output (`64K`) / `toolCalling` / `vision` / `apiType` ရွေးပြီး `▶ Save to VS Code` နှိပ်ပါ (`↻ Check Server` နှင့် `/slots` usage ပါသည်)။

## $\color{red}{\text{၃။ Manual Config}}$

`Ctrl+Shift+P` → `Chat: Manage Language Models` → **Add Models** > **Custom Endpoint** မှ `chatLanguageModels.json` ထဲ ထည့်ပါ (စက်တူလျှင် `127.0.0.1` သုံးပါ)။

```json
[
  {
    "name": "Llama.cpp",
    "vendor": "customendpoint",
    "apiKey": "local",
    "apiType": "chat-completions",
    "models": [
      {
        "id": "inkling-2-mini",
        "name": "Inkling 2 Mini",
        "url": "http://192.168.1.34:8081/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "maxInputTokens": 196608,
        "maxOutputTokens": 65536
      },
      {
        "id": "qwen3.6-35b-a3b",
        "name": "Qwen3.6-35B-A3B",
        "url": "http://192.168.1.34:8081/v1/chat/completions",
        "toolCalling": true,
        "vision": true,
        "maxInputTokens": 196608,
        "maxOutputTokens": 65536
      },
      {
        "id": "qwen3-coder-30b-a3b",
        "name": "Qwen3-Coder-30B-A3B",
        "url": "http://192.168.1.34:8081/v1/chat/completions",
        "toolCalling": true,
        "vision": false,
        "maxInputTokens": 196608,
        "maxOutputTokens": 65536
      }
    ]
  }
]
```

- `id` == server `--alias` ဖြစ်ရမည်။ `maxInputTokens + maxOutputTokens <= 262144`။

## $\color{red}{\text{၄။ ပြဿနာဖြေရှင်းနည်း}}$

| ပြဿနာ | ဖြေရှင်းနည်း |
|---|---|
| ချိတ်ဆက်မရ | `--host 0.0.0.0 --port 8081` စစ် |
| Model error | `id` နှင့် `--alias` တူမတူ စစ် |
| Tool call မရ / `<\|im_start\|>` ထွက် | `--jinja` နှင့် `toolCalling: true` စစ် |
| နှေး / OOM / ရပ် | `--ctx-size` (`128K`) နှင့် `maxInputTokens` / `maxOutputTokens` လျှော့ |

## $\color{red}{\text{References}}$

- [app.py](./app.py) · [requirements.txt](./requirements.txt) · [setup_env.sh](./setup_env.sh) · [run.sh](./run.sh) · [assets/client_app.png](./assets/client_app.png)
- [Local GGUF Model Server](../01_server_app/README.md) · [Desktop specs](../To_Learn/desktop_specs.md)
