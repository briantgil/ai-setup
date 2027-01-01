# AI Setup for Coding
Combine open source (local) and proprietary (cloud) models for VS Code setup to optimize cost and performance

## Laptop specs
| **Component** | **Spec** |
|---------------|-----------|
| **Brand**     |      Asus     |
| **Model**     |      Vivobook S 14     |
| **Processor** |      Inte Core Ultra 7 258V     |
| **RAM**       |      32GB DDR5     |
| **Storage**   |      1TB M.2 SSD     |
| **Graphics**  |      Intel Arc 140V     |
| **OS**        |      Windows 11     |
| **PSU**       |      65W     |

## Setup for native-Windows

### Install Ollama (AI Model Package Manager and Engine)
1. download [Ollama for Windows](https://ollama.com/download/OllamaSetup.exe)
2. double-click exe to install Ollama.

### Install Node.js
```powershell
# Download and install fnm:
winget install Schniz.fnm

# In lieu of restarting the shell
fnm env --use-on-cd --shell powershell | Out-String | Invoke-Expression

# Download and install Node.js:
fnm install --use 26

# Verify the Node.js version:
node -v # Should print "v26.15.1".

# Verify npm version:
npm -v # Should print "11.21.3".
```

### Get Open Source AI Models
1. open PowerShell and run this command: ` ollama run qwen2.5-coder:7b`
2. open browser and go to: http://127.0.0.1:11434/
3. look for the output: `Ollama is running`
4. type `/bye` to end terminal chat session
5. use these helpful commands
```powershell
ollama list
ollama ps
ollama serve 
ollama run <model_name>:<size>
ollama stop <model_name>:<size>
```

### Install VS Code AI Extensions
1. open VS Code and install this extension: Continue - open-source AI code agent from continue.dev
2. Continue sidebar is added

### Get Google AI Studio API Key
1. go to: https://aistudio.google.com/api-keys
2. copy API key
3. if Billing Tier is on Free Tier and you are a Google AI PRO subscriber, you can redeem $10/month in credits 
    1. click the guided credit-claim prompt in the bottom-left sidebar -- prompt was smalll and hard to find, another offer was on top that I had to close to see it
    2. added a minimum prepay credit for $5
    2. consider setting a [Rate Limit](https://aistudio.google.com/rate-limit)
    3. verify LLM usage using [Logs](https://aistudio.google.com/logs)

### Configure AI Settings
1. open `C:\Users\<YOUR USERNAME>\.continue\config.yaml`
2. replace the content with the following:

```yaml
name: Local & Gemini Setup
version: 0.0.1
schema: v1

models:
  - name: Gemini 3.1 Pro
    provider: gemini
    model: gemini-3.1-pro-preview
    apiKey: <YOUR APIKEY> 
    roles:
      - chat
      - edit
      - apply

  - name: Qwen 2.5 Coder 7B (Local)
    provider: ollama
    model: qwen2.5-coder:7b
    apiBase: http://localhost:11434
    roles:
      - chat
      - edit
      - apply
      - autocomplete
```

3. Reload VS Code to apply the changes by `CTRL+SHIFT+P` > Developer: Reload Window
4. now you can toggle between models in the Continue chat pane

***This setup does not waste tokens on autocomplete, instead uses the local LLM for that***

## Using setup with WSL 

***local LLM is very slow on my laptop***

1. in Windows, add `%USERPROFILE%\.wslconfig`

```ini
[wsl2]
networkingMode=mirrored
```

2. shutdown WSL `wsl --shutdown` and restart it
3. in WSL, verify networking `curl http://localhost:11434`
4. install Continue VS Code extension for WSL
4. copy Windows Continue config to WSL

```bash
mkdir -p ~/.continue
cp /mnt/c/Users/$USER/.continue/config.yaml ~/.continue/config.yaml
```

5. open VS Code in WSL `code .`

## LM Studio (uses GPU over CPU)

### LM Studio
Download and install [LM Studio](https://lmstudio.ai/download)

### Qwen Coder
LM Studio > Model Search: `Qwen2.5-Coder-7B-Instruct-GGUF`, `Q4 KM` > Download
Model Server > Load Model >  
Model Server > Start Server

### Continue

C:\Users\sysadmin\.continue\config.yaml
```yaml
  - name: LM Studio Local
    provider: lmstudio
    model: AUTODETECT # or paste the exact model ID shown in LM Studio's server tab
    apiBase: http://localhost:1234/v1
    roles:
      - chat
      - edit
      - apply
```

## Roadmap
1. llama.cpp
2. LM Studio Bionic (Agent)
2. Hermes (Harness/Agent)
3. Model benchmarks



