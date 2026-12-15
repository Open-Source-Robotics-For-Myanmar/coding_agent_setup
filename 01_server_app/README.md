# $\color{#00c853}{\text{Local Server တည်ဆောက်ခြင်း နှင့် GUI App}}$

Ubuntu 22.04 + RTX 3060 (12 GB) + 64 GB RAM တွင် **Inkling 2 Mini**၊ **Qwen3.6-35B-A3B**၊ **Qwen3-Coder-30B-A3B-Instruct** ကို `llama-server` ဖြင့် GUI သို့မဟုတ် CLI မှ run ရန်ဖြစ်သည်။ System CUDA မပြောင်းပါ။ အဆင့် ၂–၄ ကို တစ်ကြိမ်သာ လုပ်ပါ။

![Local GGUF Model Server](./assets/gui_app.png)

## $\color{red}{\text{၁။ ကြိုတင်စစ်ရန်}}$

```bash
nvidia-smi          # CUDA Version: 13.0
df -h "$HOME"       # Avail 66 GB အနည်းဆုံး (17.6 + 13.7 + 13.8 GB)
```

## $\color{red}{\text{၂။ llama.cpp ဒေါင်းရန်}}$

RTX 3060 (`sm_86`) အတွက် `cuda13-older` build ကို သုံးသည်။

```bash
sudo apt install -y aria2
mkdir -p "$HOME/tools/coding_agent" && cd "$HOME/tools/coding_agent"
aria2c -x 16 -s 16 -c -o llama.tar.gz \
  https://github.com/unslothai/llama.cpp/releases/download/b12966-mix-e49c75f/app-b12966-mix-e49c75f-linux-x64-cuda13-older.tar.gz
mkdir -p llama.cpp && tar -xzf llama.tar.gz -C llama.cpp
./llama.cpp/llama-server --version
./llama.cpp/llama-server --help | grep -- --moe-cache-mib
```

## $\color{red}{\text{၃။ CUDA 13 library ထည့်ရန်}}$

```bash
cd "$HOME/tools/coding_agent"
mkdir -p wheels cuda13-libs
aria2c -x 16 -s 16 -c -d wheels \
  https://files.pythonhosted.org/packages/2e/24/d1558f3b68b1d26e706813b1d10aa1d785e4698c425af8db8edc3dced472/nvidia_cuda_runtime-13.0.96-py3-none-manylinux2014_x86_64.manylinux_2_17_x86_64.whl
aria2c -x 16 -s 16 -c -d wheels \
  https://files.pythonhosted.org/packages/28/d4/30e630055d8e0f7058cc0d39e562c965d692f4735537d3f02f45d579a280/nvidia_cublas-13.0.2.14-py3-none-manylinux_2_27_x86_64.whl
for w in wheels/*.whl; do python3 -m zipfile -e "$w" cuda13-libs; done
rm -rf wheels

export LD_LIBRARY_PATH="$HOME/tools/coding_agent/cuda13-libs/nvidia/cu13/lib"
./llama.cpp/llama-server --list-devices
```

`CUDA0: NVIDIA GeForce RTX 3060` ပြရမည်။

## $\color{red}{\text{၄။ Model ဒေါင်းရန်}}$

Model များကို `$HOME/models/` အောက်တွင် သီးခြား folder ခွဲထားပါ။

| Model | Folder | Default Quant | Optional |
|---|---|---|---|
| Inkling 2 Mini | `Inkling-2-Mini-GGUF` | `UD-Q4_K_XL` (17.6 GB) + `mmproj-F16` (639 MB) | — |
| Qwen3.6-35B-A3B | `Qwen3.6-35B-A3B-GGUF` | `UD-IQ3_S` (13.7 GB) + `mmproj-F16` (899 MB) | `UD-IQ2_M` (11.5 GB) |
| Qwen3-Coder-30B-A3B-Instruct | `Qwen3-Coder-30B-A3B-Instruct-GGUF` | `UD-Q3_K_XL` (13.8 GB) | `UD-Q2_K_XL` (11.8 GB) |

### $\color{cyan}{\text{Inkling 2 Mini}}$

```bash
mkdir -p "$HOME/models/Inkling-2-Mini-GGUF" && cd "$HOME/models/Inkling-2-Mini-GGUF"
aria2c -x 16 -s 16 -k 1M -c -o Inkling-2-Mini-UD-Q4_K_XL.gguf \
  https://huggingface.co/unsloth/Inkling-2-Mini-GGUF/resolve/main/Inkling-2-Mini-UD-Q4_K_XL.gguf
aria2c -x 16 -s 16 -k 1M -c -o mmproj-F16.gguf \
  https://huggingface.co/unsloth/Inkling-2-Mini-GGUF/resolve/main/mmproj-F16.gguf
```

### $\color{cyan}{\text{Qwen3.6-35B-A3B}}$

```bash
mkdir -p "$HOME/models/Qwen3.6-35B-A3B-GGUF" && cd "$HOME/models/Qwen3.6-35B-A3B-GGUF"
aria2c -x 16 -s 16 -k 1M -c -o Qwen3.6-35B-A3B-UD-IQ3_S.gguf \
  https://huggingface.co/unsloth/Qwen3.6-35B-A3B-GGUF/resolve/main/Qwen3.6-35B-A3B-UD-IQ3_S.gguf
aria2c -x 16 -s 16 -k 1M -c -o mmproj-F16.gguf \
  https://huggingface.co/unsloth/Qwen3.6-35B-A3B-GGUF/resolve/main/mmproj-F16.gguf

# Optional (11.5 GB — VRAM ချောင်ချင်လျှင်)
aria2c -x 16 -s 16 -k 1M -c -o Qwen3.6-35B-A3B-UD-IQ2_M.gguf \
  https://huggingface.co/unsloth/Qwen3.6-35B-A3B-GGUF/resolve/main/Qwen3.6-35B-A3B-UD-IQ2_M.gguf
```

### $\color{cyan}{\text{Qwen3-Coder-30B-A3B-Instruct}}$

```bash
mkdir -p "$HOME/models/Qwen3-Coder-30B-A3B-Instruct-GGUF" && cd "$HOME/models/Qwen3-Coder-30B-A3B-Instruct-GGUF"
aria2c -x 16 -s 16 -k 1M -c -o Qwen3-Coder-30B-A3B-Instruct-UD-Q3_K_XL.gguf \
  https://huggingface.co/unsloth/Qwen3-Coder-30B-A3B-Instruct-GGUF/resolve/main/Qwen3-Coder-30B-A3B-Instruct-UD-Q3_K_XL.gguf

# Optional (11.8 GB / 10.3 GB)
aria2c -x 16 -s 16 -k 1M -c -o Qwen3-Coder-30B-A3B-Instruct-UD-Q2_K_XL.gguf \
  https://huggingface.co/unsloth/Qwen3-Coder-30B-A3B-Instruct-GGUF/resolve/main/Qwen3-Coder-30B-A3B-Instruct-UD-Q2_K_XL.gguf

aria2c -x 16 -s 16 -k 1M -c -o Qwen3-Coder-30B-A3B-Instruct-UD-IQ2_XXS.gguf \
  https://huggingface.co/unsloth/Qwen3-Coder-30B-A3B-Instruct-GGUF/resolve/main/Qwen3-Coder-30B-A3B-Instruct-UD-IQ2_XXS.gguf
```

## $\color{red}{\text{၅။ GUI App ဖြင့် Run ရန်}}$

`01_server_app/app.py` သည် `$HOME/models` ထဲက `.gguf` များကို ရှာပြီး `llama-server` ကို Start/Stop/Restart လုပ်ပေးသည်။ တစ်ကြိမ်လျှင် server တစ်ခုသာ run ပါ။

- **Model Defaults**:

| Model | Context | KV cache | Vision | Thinking |
|---|---:|---|---|---|
| Inkling 2 Mini | `256K` | `q8_0` | `mmproj` ရှိလျှင် | ဖွင့်/ပိတ်နိုင် |
| Qwen3.6-35B-A3B | `256K` | `q8_0` | `mmproj` ရှိလျှင် | ဖွင့်/ပိတ်နိုင် |
| Qwen3-Coder-30B-A3B | `256K` | `q4_0` | မရ | မရ |

- **Options**: Context (`2K`–`1M`, `256K` ကျော်လျှင် Yarn auto), KV (`q8_0`/`q4_0`/`f16`), `Thinking`, `Vision`, `Parallel` (`1`–`4`), `Host`/`Port`/`Alias`။
- **Auto Flags**: `--jinja`, `--n-predict -1`, `-ngl 99`, `-fa on`, `-cmoe --moe-cache-mib auto` နှင့် local CUDA 13 `LD_LIBRARY_PATH`။

```bash
# Tkinter မရှိလျှင်: sudo apt install python3-tk
cd 01_server_app
./setup_env.sh   # ပထမအကြိမ်သာ
./run.sh --check # status စစ်ရန် (optional)
./run.sh         # GUI ဖွင့် → Model ရွေး → ▶ Start
```

Ready ဖြစ်လျှင် `Open Browser` (`http://127.0.0.1:8081`) သို့မဟုတ် `curl` ဖြင့် စမ်းပါ:

```bash
curl http://127.0.0.1:8081/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"inkling-2-mini","messages":[{"role":"user","content":"မင်္ဂလာပါ"}],"max_tokens":2048}'
```

**ဖိုင်များ**: [app.py](./app.py) · [requirements.txt](./requirements.txt) · [setup_env.sh](./setup_env.sh) · [run.sh](./run.sh) · [assets/gui_app.png](./assets/gui_app.png)

## $\color{red}{\text{၆။ CLI ဖြင့် Run ရန်}}$

အောက်ပါ setup ကို အရင် run ပြီးမှ model တစ်ခုကို ရွေး run ပါ (`Ctrl+C` ဖြင့် ပိတ်နိုင်သည်)။

```bash
cd "$HOME/tools/coding_agent"
export LD_LIBRARY_PATH="$HOME/tools/coding_agent/cuda13-libs/nvidia/cu13/lib"
```

### $\color{cyan}{\text{၆.၁ Inkling 2 Mini}}$

```bash
./llama.cpp/llama-server \
  --model "$HOME/models/Inkling-2-Mini-GGUF/Inkling-2-Mini-UD-Q4_K_XL.gguf" \
  --mmproj "$HOME/models/Inkling-2-Mini-GGUF/mmproj-F16.gguf" \
  --ctx-size 262144 \
  --n-predict -1 \
  --reasoning-effort none \
  --temp 1.0 \
  --top-p 1.0 \
  --top-k 0 \
  --min-p 0.0 \
  --presence-penalty 0.5 \
  --repeat-penalty 1.0 \
  --jinja \
  -ngl 99 \
  -cmoe --moe-cache-mib auto \
  --no-mmproj-offload \
  -fa on \
  --ubatch-size 256 \
  -ctk q8_0 -ctv q8_0 \
  --parallel 1 \
  --alias inkling-2-mini \
  --host 0.0.0.0 \
  --port 8081 \
  --slot-save-path "$HOME/tools/coding_agent/slots"
```

### $\color{cyan}{\text{၆.၂ Qwen3.6-35B-A3B}}$

```bash
./llama.cpp/llama-server \
  --model "$HOME/models/Qwen3.6-35B-A3B-GGUF/Qwen3.6-35B-A3B-UD-IQ3_S.gguf" \
  --mmproj "$HOME/models/Qwen3.6-35B-A3B-GGUF/mmproj-F16.gguf" \
  --chat-template-kwargs '{"enable_thinking": false}' \
  --ctx-size 262144 \
  --n-predict -1 \
  --temp 0.7 \
  --top-p 0.8 \
  --top-k 20 \
  --min-p 0.0 \
  --presence-penalty 1.5 \
  --repeat-penalty 1.0 \
  --jinja \
  -ngl 99 \
  -cmoe --moe-cache-mib auto \
  --no-mmproj-offload \
  -fa on \
  --ubatch-size 512 \
  -ctk q8_0 -ctv q8_0 \
  --parallel 1 \
  --alias qwen3.6-35b-a3b \
  --host 0.0.0.0 \
  --port 8081 \
  --slot-save-path "$HOME/tools/coding_agent/slots"
```

- Thinking ဖွင့်ရန်: `enable_thinking: true` နှင့် `--temp 1.0 --top-p 0.95`။
- `512K` Yarn: `--ctx-size 524288 --rope-scaling yarn --rope-scale 2 --yarn-orig-ctx 262144`။

### $\color{cyan}{\text{၆.၃ Qwen3-Coder-30B-A3B-Instruct}}$

```bash
./llama.cpp/llama-server \
  --model "$HOME/models/Qwen3-Coder-30B-A3B-Instruct-GGUF/Qwen3-Coder-30B-A3B-Instruct-UD-Q3_K_XL.gguf" \
  --ctx-size 262144 \
  --n-predict -1 \
  --temp 0.7 \
  --top-p 0.8 \
  --top-k 20 \
  --min-p 0.0 \
  --repeat-penalty 1.05 \
  --jinja \
  -ngl 99 \
  -cmoe --moe-cache-mib auto \
  --no-mmproj-offload \
  -fa on \
  --ubatch-size 512 \
  -ctk q4_0 -ctv q4_0 \
  --parallel 1 \
  --alias qwen3-coder-30b-a3b \
  --host 0.0.0.0 \
  --port 8081 \
  --slot-save-path "$HOME/tools/coding_agent/slots"
```

*(48 layer လုံး full attention ဖြစ်လို့ `-ctk q4_0 -ctv q4_0` သုံးထားသည်။)*

## $\color{red}{\text{၇။ ပြဿနာဖြေရှင်းနည်း}}$

| ပြဿနာ | ဖြေရှင်းနည်း |
|---|---|
| `CUDA out of memory` | `-ngl` သို့မဟုတ် `--ctx-size` လျှော့ (Qwen3-Coder တွင် `UD-Q2_K_XL`/`UD-IQ2_XXS` ပြောင်း) |
| Model load မအောင်မြင် | `--ctx-size 2048` ဖြင့် စမ်း |
| GPU မသုံး | `LD_LIBRARY_PATH` ပါမပါ စစ် |
| `<\|im_start\|>` များ ထွက်လာ | `--jinja` ပါမပါ စစ် |

## $\color{red}{\text{References}}$

- [Unsloth llama.cpp b12966-mix-e49c75f](https://github.com/unslothai/llama.cpp/releases/tag/b12966-mix-e49c75f)
- [Inkling 2 Mini GGUF](https://huggingface.co/unsloth/Inkling-2-Mini-GGUF) · [Run Guide](https://unsloth.ai/docs/models/inkling-2-mini)
- [Qwen3.6-35B-A3B GGUF](https://huggingface.co/unsloth/Qwen3.6-35B-A3B-GGUF) · [Run Guide](https://docs.unsloth.ai/models/qwen3.6)
- [Qwen3-Coder-30B-A3B-Instruct GGUF](https://huggingface.co/unsloth/Qwen3-Coder-30B-A3B-Instruct-GGUF)
- [Desktop specs](../To_Learn/desktop_specs.md) · [Recommended models](../To_Learn/99_recommended_models.md) · [Server params](../To_Learn/88_server_setup_params.md) · [Context tests](../To_Learn/01_inkling_2_mini_context_size_test.md)
- [VS Code Copilot setup](../02_copilot_client_app/README.md) · [OpenCode setup](../03_opencode_client_app/README.md)
