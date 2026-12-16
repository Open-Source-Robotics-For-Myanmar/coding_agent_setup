# $\color{#00c853}{\text{OpenCode GUI နှင့် CLI ချိတ်ဆက်ခြင်း}}$

Local `llama.cpp` server ကို OpenCode Desktop သို့မဟုတ် CLI ဖြင့် သုံးရန် လမ်းညွှန်ဖြစ်သည်။

> Install ပြီးရင် config ထည့်ရန် **GUI helper → အပိုင်း ၄**၊ **terminal/manual → အပိုင်း ၅** ကိုသွားပါ။ Config တစ်ခုတည်းကို GUI နှင့် CLI နှစ်ခုလုံးက ဖတ်သည်။

![OpenCode Client Config](./assets/client_app.png)

## $\color{red}{\text{၁။ Server စစ်ရန်}}$

[Local GGUF Model Server](../01_server_app/README.md) အတိုင်း server run ထားပြီး endpoint ကို စစ်ပါ:

```bash
curl http://192.168.1.34:8081/v1/models
```

## $\color{red}{\text{၂။ OpenCode with GUI}}$

OpenCode Desktop ကို [official download page](https://opencode.ai/desktop) မှ download လုပ်ပါ။ Ubuntu/Debian x64 `.deb` အတွက်:

```bash
cd ~/Downloads
sudo apt install ./opencode-desktop-linux-amd64.deb
```

AppImage သုံးလျှင် download folder ထဲကနေ:

```bash
cd ~/Downloads
chmod +x opencode-desktop-linux-x86_64.AppImage
./opencode-desktop-linux-x86_64.AppImage
```


> [!NOTE]
> Install ပြီး config ထည့်ရန်: GUI helper ကိုသုံးပါက **အပိုင်း ၄**၊ terminal မှထည့်ပါက **အပိုင်း ၅** ကိုသွားပါ။

## $\color{red}{\text{၃။ OpenCode with CLI}}$

Install နည်းတစ်ခုသာ ရွေးပါ။ ပုံမှန်အားဖြင့် official installer က နောက်ဆုံး version ကိုတပ်သည်:

```bash
curl -fsSL https://opencode.ai/v2/install | bash
opencode --version
```

`2.4.6` ကိုပဲ သုံးလိုလျှင် installer ကို version pin လုပ်ပါ:

```bash
curl -fsSL https://opencode.ai/v2/install | bash -s -- --version 2.4.6
opencode --version
```

သို့မဟုတ် Snap:

```bash
sudo snap install opencode
opencode --version
```



> [!NOTE]
> Install ပြီး config ထည့်ရန်: GUI helper ကိုသုံးပါက **အပိုင်း ၄**၊ terminal မှထည့်ပါက **အပိုင်း ၅** ကိုသွားပါ။

VS Code extension သည် optional ဖြစ်သည်: `Ctrl+Shift+X` → **OpenCode** ကိုရှာပါ။

Project ထဲကနေ CLI ဖွင့်ပြီး config ရှိ model ကိုရွေးပါ:

```bash
cd /path/to/your/project
opencode
# /models မှ llama-cpp/<model-id> ကိုရွေးပါ
```

## $\color{red}{\text{၄။ GUI ဖြင့် Config ထည့်ရန်}}$

ဒီနည်းက OpenCode Desktop နဲ့ CLI နှစ်ခုလုံးအတွက် config သိမ်းပေးသည်။

```bash
# Tkinter မရှိလျှင်: sudo apt install python3-tk
cd 03_opencode_client_app
./setup_env.sh   # ပထမအကြိမ်သာ
./run.sh
```

Model ရွေးပြီး `▶ Save to OpenCode` နှိပ်ပါ။ Desktop မှ project ဖွင့်ပါ၊ CLI မှ `opencode` ဖွင့်ပါ။

## $\color{red}{\text{၅။ Terminal ဖြင့် Config ထည့်ရန်}}$

ဖိုင်ကို terminal မှဖွင့်ပါ။ မရှိသေးလျှင်လည်း ဒီ command က ဖန်တီးပေးသည်:

```bash
mkdir -p ~/.config/opencode
nano ~/.config/opencode/opencode.jsonc
```

အောက်ပါ provider config ကိုထည့်ပါ။ Server နဲ့တစ်စက်တည်းဆို `192.168.1.34` အစား `127.0.0.1` သုံးပါ:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "model": "llama-cpp/inkling-2-mini",
  "providers": {
    "llama-cpp": {
      "name": "llama.cpp",
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": { "baseURL": "http://192.168.1.34:8081/v1" },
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

ရှိပြီးသား config ကိုမဖျက်ဘဲ provider ကိုပေါင်းထည့်ပါ။ `modelID` ကို server `--alias` နဲ့တူအောင်ထားပါ။ Server တစ်ကြိမ်လျှင် model တစ်ခုသာ run နိုင်သည်။

## $\color{red}{\text{၆။ ပြဿနာဖြေရှင်းနည်း}}$

| ပြဿနာ | ဖြေရှင်းနည်း |
|---|---|
| ချိတ်ဆက်မရ | `--host 0.0.0.0 --port 8081` စစ် |
| Model မတွေ့ / Error | `providers.llama-cpp`, `package`, `modelID` နှင့် `--alias` တူမတူ စစ် |
| Tool call မရ / `<\|im_start\|>` ထွက် | `--jinja` နှင့် `capabilities.tools: true` စစ် |
| နှေး / OOM / ရပ် | `--ctx-size` (`128K`) နှင့် `limit.*` လျှော့ |

## $\color{red}{\text{References}}$

- [app.py](./app.py) · [requirements.txt](./requirements.txt) · [setup_env.sh](./setup_env.sh) · [run.sh](./run.sh) · [assets/client_app.png](./assets/client_app.png)
- [OpenCode Desktop download](https://opencode.ai/desktop) · [OpenCode config docs](https://opencode.ai/docs/config/) · [OpenCode provider docs](https://opencode.ai/docs/providers/)
- [Local GGUF Model Server](../01_server_app/README.md) · [VS Code Copilot Client](../02_copilot_client_app/README.md) · [Desktop specs](../To_Learn/desktop_specs.md)
