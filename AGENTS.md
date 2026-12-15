# $\color{#00c853}{\text{AGENTS.md}}$



## $\color{red}{\text{Source of truth}}$



## $\color{red}{\text{ရေးသားပုံ}}$

- မြန်မာလိုရေးပါ။ နည်းပညာအမည်၊ command၊ ဖိုင်လမ်းကြောင်းကို English အတိုင်းထားပါ။ တိုတိုရှင်းရှင်း ရေးပါ။
- ဖြေချက်တိုင်းမှာ ဖိုင်လမ်းကြောင်း (repo-relative) ထည့်ပါ။ အဆုံးမှာ `References:` ပါပါ။

## $\color{red}{\text{Markdown စည်းမျဉ်း}}$

- ခေါင်းစဉ်အဆင့်အလိုက် အရောင်ကို LaTeX နဲ့ ပေးပါ (ခေါင်းစဉ်စာသားကို `\text{...}` ထဲထည့်):
  - `#` → အစိမ်း: `# $\color{#00c853}{\text{ခေါင်းစဉ်}}$`
  - `##` → အနီ: `## $\color{red}{\text{ခေါင်းစဉ်}}$`
  - `###` → cyan: `### $\color{cyan}{\text{ခေါင်းစဉ်}}$`
- မေးခွန်းခေါင်းစဉ် (`## Qn. ...`) က `##` ဖြစ်လို့ အနီပါ: `## $\color{red}{\text{Q1. မေးခွန်း}}$`
- ခေါင်းစဉ်ထဲမှာ `$`၊ `_`၊ `%`၊ `#`၊ `&`၊ `{`၊ `}`၊ `\` တွေ မသုံးပါနဲ့ (LaTeX ကွဲနိုင်လို့)။ code နာမည်တွေ လိုရင် ခေါင်းစဉ်အောက်က စာကြောင်းမှာ ရေးပါ။
- `####` နဲ့ အောက်ဆင့်တွေကို ပုံမှန်ထားပါ။
- အသုံးပြုသူက ဖိုင်ကို ကြိုဖွင့်ထားရင် အဲဒီဖိုင်ထဲ ဖြည့်ပါ။ planning/notes ဖိုင်တွေကို ကိုယ်ဘာသာ မထည့်ပါနဲ့။

## $\color{red}{\text{README ရေးသားနည်း}}$

- **Repo အလိုက် လိုက်လျောညီထွေဖြစ်စေခြင်း**: Repo အမျိုးအစားနှင့် အရွယ်အစား (library, CLI, app, ROS package, docs) အလိုက် လိုအပ်သော section များကိုသာ ရွေးသုံးပါ။ မသက်ဆိုင်သော section (ဥပမာ benchmark, GUI gallery) များကို အတင်းမထည့်ပါနှင့်။
- **Hero Header**: Centered title + 1-line summary + badges + quick nav links (README ရှည်လျှင်) + `> [!NOTE]` callout။ Demo/screenshot ရှိမှသာ clickable image + `<sub>` caption ထည့်ပါ။
- **အစဉ်လိုက် ဖွဲ့စည်းပုံ**: Root README တွင် `Features` → `Architecture` → `Quick Start` → `Usage / Config` → `Benchmarks / Gallery` (ရှိလျှင်) → `Documentation` → `References` အစဉ်အတိုင်း စီပါ။ Sub-folder README များကို ပိုမိုတိုရှင်းစွာ ရေးပါ။
- **Visual & Callouts**:
  - Architecture / flow ရှင်းပြရန် လိုလျှင် colored `mermaid` (`flowchart TB`/`LR` + `classDef`) သုံးပါ (node label များကို `"..."` ထဲထည့်ပြီး HTML tag မသုံးပါနှင့်)။
  - အရေးကြီးချက်များအတွက် GitHub alerts (`[!NOTE]`, `[!IMPORTANT]`, `[!TIP]`, `[!WARNING]`) ကို သင့်သလို သုံးပါ။
  - ပုံ ၂ ပုံနှင့်အထက် ရှိလျှင် `<details>` collapsible preview သို့မဟုတ် multi-column HTML `<table>` (`<a><img></a>` + `<sub>` caption) ဖြင့် သပ်ရပ်စွာ စီပါ။
- **တိုရှင်း & တိကျမှု**: စာပိုဒ်အရှည် ရှောင်ပြီး table, bullet နှင့် copy-pasteable command block သုံးပါ။ Flag များသော CLI command များကို တစ်ကြောင်းစီ ညီညီညာညာ ခွဲရေးပါ။ ဖိုင်လမ်းကြောင်း၊ command နှင့် ကိန်းဂဏန်းများကို repo ဖိုင်အစစ်မှ စစ်ပြီးမှ ထည့်ပါ။
