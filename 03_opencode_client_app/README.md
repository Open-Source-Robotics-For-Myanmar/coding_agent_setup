# $\color{#00c853}{\text{OpenCode ချိတ်ဆက်ခြင်း}}$

Local `llama.cpp` server (`192.168.1.34:8081`) ကို OpenCode (`opencode.jsonc`) နှင့် ချိတ်ရန်ဖြစ်သည်။

![OpenCode Client Config](./assets/client_app.png)

## $\color{red}{\text{၁။ Server စစ်ရန် နှင့် Install}}$

[01_server_app/README.md](../01_server_app/README.md) အတိုင်း server run ထားပြီး install လုပ်ပါ:

```bash
curl http://192.168.1.34:8081/v1/models

curl -fsSL https://opencode.ai/v2/install | bash -s -- --version 2.4.6
opencode --version
sudo snap install opencode
```

- VS Code Extensions (`Ctrl+Shift+X`) မှ **OpenCode** extension install လုပ်ပါ။

## $\color{red}{\text{၂။ GUI ဖြင့် ချိတ်ရန်}}$

`~/.config/opencode/opencode.jsonc` ထဲသို့ `providers.llama-cpp` ကို merge ရေးပေးသည်။

```bash
# Tkinter မရှိလျှင်: sudo apt install python3-tk
cd 03_opencode_client_app
./setup_env.sh   # ပထမအကြိမ်သာ
./run.sh --check # config နှင့် server စစ်ရန်
./run.sh         # GUI ဖွင့်ရန်
```

- Model / Context (`256K`) / Max Output (`64K`) / `tools` / `input` ရွေးပြီး `▶ Save to OpenCode` နှိပ်ပါ (`↻ Check Server` နှင့် `/slots` usage ပါသည်)။

## $\color{red}{\text{၃။ Manual Config}}$

`~/.config/opencode/opencode.jsonc` (သို့) project root ရှိ `opencode.jsonc` ထဲ ထည့်ပါ (စက်တူလျှင် `127.0.0.1` သုံးပါ)။

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "model": "llama-cpp/inkling-2-mini",
  "providers": {
    "llama-cpp": {
      "name": "llama.cpp",
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": {
        "baseURL": "http://192.168.1.34:8081/v1"
      },
      "models": {
        "inkling-2-mini": {
          "modelID": "inkling-2-mini",
          "name": "Inkling 2 Mini",
          "capabilities": {
            "tools": true,
            "input": ["text", "image"],
            "output": ["text"]
          },
          "limit": {
            "context": 262144,
            "input": 196608,
            "output": 65536
          }
        },
        "qwen3.6-35b-a3b": {
          "modelID": "qwen3.6-35b-a3b",
          "name": "Qwen3.6-35B-A3B",
          "capabilities": {
            "tools": true,
            "input": ["text", "image"],
            "output": ["text"]
          },
          "limit": {
            "context": 262144,
            "input": 196608,
            "output": 65536
          }
        },
        "qwen3-coder-30b-a3b": {
          "modelID": "qwen3-coder-30b-a3b",
          "name": "Qwen3-Coder-30B-A3B",
          "capabilities": {
            "tools": true,
            "input": ["text"],
            "output": ["text"]
          },
          "limit": {
            "context": 262144,
            "input": 131072,
            "output": 65536
          }
        }
      }
    }
  }
}
```

- `modelID` == server `--alias` ဖြစ်ရမည်။ `limit.input + limit.output <= limit.context` (`262144`)။

## $\color{red}{\text{၄။ အသုံးပြုပုံ}}$

```bash
cd /path/to/your/project
opencode                                        # /models မှ llama-cpp/... ရွေးပါ
opencode run --model llama-cpp/inkling-2-mini "Repository ကို အနှစ်ချုပ်ပြပါ"
```

## $\color{red}{\text{၅။ ပြဿနာဖြေရှင်းနည်း}}$

| ပြဿနာ | ဖြေရှင်းနည်း |
|---|---|
| ချိတ်ဆက်မရ | `--host 0.0.0.0 --port 8081` စစ် |
| Model မတွေ့ / Error | `providers.llama-cpp`, `package`, `modelID` နှင့် `--alias` တူမတူ စစ် |
| Tool call မရ / `<\|im_start\|>` ထွက် | `--jinja` နှင့် `capabilities.tools: true` စစ် |
| နှေး / OOM / ရပ် | `--ctx-size` (`128K`) နှင့် `limit.*` လျှော့ |

## $\color{red}{\text{References}}$

- [app.py](./app.py) · [requirements.txt](./requirements.txt) · [setup_env.sh](./setup_env.sh) · [run.sh](./run.sh) · [assets/client_app.png](./assets/client_app.png)
- [OpenCode config docs](https://opencode.ai/docs/config/)
- [Local GGUF Model Server](../01_server_app/README.md) · [VS Code Copilot Client](../02_copilot_client_app/README.md) · [Desktop specs](../To_Learn/desktop_specs.md)
