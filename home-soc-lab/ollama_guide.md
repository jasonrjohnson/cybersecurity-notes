# Complete Guide: Setting Up Ollama on Windows with Qwen2.5-Coder 32B

This guide provides detailed, step-by-step instructions for installing and using Ollama on Windows with the Qwen2.5-Coder 32B model for local AI coding assistance.

---

## Table of Contents

1. [System Requirements](#system-requirements)
2. [Pre-Installation Checklist](#pre-installation-checklist)
3. [Downloading Ollama](#downloading-ollama)
4. [Installing Ollama](#installing-ollama)
5. [Verifying Installation](#verifying-installation)
6. [Understanding Ollama Basics](#understanding-ollama-basics)
7. [Installing Qwen2.5-Coder 32B](#installing-qwen25-coder-32b)
8. [Using Qwen2.5-Coder 32B](#using-qwen25-coder-32b)
9. [Advanced Configuration](#advanced-configuration)
10. [Troubleshooting](#troubleshooting)
11. [Best Practices](#best-practices)
12. [Uninstallation](#uninstallation)

---

## System Requirements

### Minimum Requirements
- **Operating System**: Windows 10 (64-bit) or Windows 11
- **RAM**: 32GB (minimum for Qwen2.5-Coder 32B)
- **Storage**: 25GB free disk space (20GB for model + 5GB overhead)
- **Processor**: Modern multi-core CPU (Intel i5/AMD Ryzen 5 or better)

### Recommended Requirements (Your System)
- **RAM**: 64GB+ (You have 128GB ✓)
- **GPU**: NVIDIA RTX series with 12GB+ VRAM (You have RTX 4070 Ti 16GB ✓)
- **Processor**: High-core-count CPU (You have 24 cores ✓)
- **Storage**: SSD with 50GB+ free space

### Software Requirements
- **Windows**: Fully updated (Windows Update completed)
- **NVIDIA Drivers**: Latest GPU drivers installed
- **Internet Connection**: Required for initial download only

---

## Pre-Installation Checklist

### Step 1: Update Windows

1. Press `Windows Key + I` to open Settings
2. Click on **Windows Update** (or **Update & Security** on Windows 10)
3. Click **Check for updates**
4. Install all available updates
5. Restart your computer if prompted
6. Repeat until no more updates are available

### Step 2: Update NVIDIA Graphics Drivers

1. **Option A: Using GeForce Experience (Recommended)**
   - Open **GeForce Experience** application
   - Click the **Drivers** tab
   - Click **Check for Updates**
   - If an update is available, click **Download**
   - After download completes, click **Express Installation**
   - Restart your computer when prompted

2. **Option B: Manual Download**
   - Go to https://www.nvidia.com/download/index.aspx
   - Select your GPU:
     - Product Type: **GeForce**
     - Product Series: **GeForce RTX 40 Series**
     - Product: **GeForce RTX 4070 Ti**
     - Operating System: **Windows 11** or **Windows 10 64-bit**
   - Click **Search**
   - Download the latest driver
   - Run the installer
   - Select **Express Installation**
   - Restart when complete

### Step 3: Verify GPU is Detected

1. Press `Windows Key + X`
2. Select **Device Manager**
3. Expand **Display adapters**
4. Verify you see: **NVIDIA GeForce RTX 4070 Ti**
5. Right-click on it and select **Properties**
6. Under **Device status**, it should say: "This device is working properly"

### Step 4: Check Available Disk Space

1. Open **File Explorer** (`Windows Key + E`)
2. Click on **This PC** in the left sidebar
3. Look at your **C: drive** (or whichever drive you'll use)
4. Ensure you have at least **50GB free space**
5. Note the drive letter for later

### Step 5: Verify RAM

1. Press `Windows Key + Pause/Break` (or `Windows Key + X` then **System**)
2. Look for **Installed RAM**
3. Verify it shows **128GB** (or close to it)

---

## Downloading Ollama

### Step 1: Open Your Web Browser

1. Open your preferred web browser (Edge, Chrome, Firefox, etc.)
2. Ensure you have a stable internet connection

### Step 2: Navigate to Ollama Website

1. In the address bar, type: `https://ollama.com`
2. Press `Enter`
3. The Ollama homepage should load

### Step 3: Go to Download Page

1. On the Ollama homepage, click the **Download** button (usually in the top navigation)
2. Or navigate directly to: `https://ollama.com/download`

### Step 4: Download the Windows Installer

1. Look for the **Windows** section
2. Click the **Download for Windows** button
3. The file `OllamaSetup.exe` will begin downloading
4. **File size**: Approximately 500MB - 800MB
5. **Download location**: Usually your `Downloads` folder

### Step 5: Wait for Download to Complete

1. Watch the download progress in your browser
2. Depending on your internet speed, this may take 2-10 minutes
3. Do not close the browser until download completes
4. You'll see a notification when the download finishes

### Step 6: Locate the Downloaded File

1. Open **File Explorer** (`Windows Key + E`)
2. Click on **Downloads** in the left sidebar
3. Look for `OllamaSetup.exe`
4. Check the file size (should be 500-800MB)
5. Note the file location: `C:\Users\[YourUsername]\Downloads\OllamaSetup.exe`

---

## Installing Ollama

### Step 1: Run the Installer

1. Navigate to your **Downloads** folder
2. Locate `OllamaSetup.exe`
3. **Right-click** on `OllamaSetup.exe`
4. Select **Run as administrator**
5. If a **User Account Control (UAC)** prompt appears:
   - Click **Yes** to allow the app to make changes

### Step 2: Installation Process

1. **Welcome Screen** (if shown):
   - Read the welcome message
   - Click **Next** or **Install**

2. **Installation Progress**:
   - A progress bar will appear
   - The installer will:
     - Extract files
     - Install Ollama to `C:\Users\[YourUsername]\AppData\Local\Programs\Ollama`
     - Create necessary directories
     - Set up Windows services
   - This takes approximately 1-3 minutes

3. **Completion Screen**:
   - You'll see "Installation Complete" or similar message
   - Click **Finish** or **Close**

### Step 3: Verify Ollama is Running

1. Look at your **System Tray** (bottom-right corner of screen, near the clock)
2. You may need to click the **up arrow** (^) to show hidden icons
3. Look for the **Ollama icon** (a white llama on black background)
4. If you see the icon, Ollama is running in the background

### Step 4: Check Installation Folders

1. Open **File Explorer** (`Windows Key + E`)
2. In the address bar, paste: `%LOCALAPPDATA%\Programs\Ollama`
3. Press `Enter`
4. You should see:
   - `ollama.exe` (the main executable)
   - Other support files
5. Go back and navigate to: `%USERPROFILE%\.ollama`
6. You should see a `models` folder (may be empty initially)

---

## Verifying Installation

### Step 1: Open Command Prompt

**Method 1: Using Search**
1. Press `Windows Key`
2. Type: `cmd`
3. Click on **Command Prompt** (you don't need to run as administrator)

**Method 2: Using Run Dialog**
1. Press `Windows Key + R`
2. Type: `cmd`
3. Press `Enter`

**Method 3: Using Windows Terminal (if installed)**
1. Press `Windows Key`
2. Type: `terminal`
3. Click on **Windows Terminal**

### Step 2: Check Ollama Version

1. In the Command Prompt window, type exactly:
   ```
   ollama --version
   ```
2. Press `Enter`
3. You should see output like:
   ```
   ollama version is 0.x.xx
   ```
4. The exact version number will vary (e.g., 0.1.29, 0.3.12, etc.)

### Step 3: Verify Ollama is in PATH

1. In Command Prompt, type:
   ```
   where ollama
   ```
2. Press `Enter`
3. You should see a path like:
   ```
   C:\Users\[YourUsername]\AppData\Local\Programs\Ollama\ollama.exe
   ```

### Step 4: Check Ollama Service Status

1. In Command Prompt, type:
   ```
   ollama serve
   ```
2. You should see output like:
   ```
   Error: listen tcp 127.0.0.1:11434: bind: Only one usage of each socket address is normally permitted.
   ```
   - This error is actually **GOOD** - it means Ollama is already running as a service
   - If you see "Ollama is now running on 127.0.0.1:11434" instead, that's also fine

3. Press `Ctrl + C` to stop (if it started a new instance)

### Step 5: Test Basic Connectivity

1. Open your web browser
2. In the address bar, type: `http://localhost:11434`
3. Press `Enter`
4. You should see: **"Ollama is running"**
5. If you see this message, the API is working correctly

---

## Understanding Ollama Basics

### How Ollama Works

**Architecture Overview**:
- **Ollama Service**: Runs in background (automatic on startup)
- **API Server**: Listens on `http://localhost:11434`
- **Model Storage**: `C:\Users\[YourUsername]\.ollama\models`
- **CLI Tool**: `ollama.exe` for command-line interaction

### Key Ollama Commands

Before installing models, familiarize yourself with these commands:

| Command | Purpose | Example |
|---------|---------|---------|
| `ollama list` | Show installed models | `ollama list` |
| `ollama pull [model]` | Download a model | `ollama pull qwen2.5-coder:32b` |
| `ollama run [model]` | Download (if needed) and run a model | `ollama run qwen2.5-coder:32b` |
| `ollama rm [model]` | Remove a model | `ollama rm qwen2.5-coder:32b` |
| `ollama ps` | Show running models | `ollama ps` |
| `ollama stop [model]` | Stop a running model | `ollama stop qwen2.5-coder:32b` |
| `ollama show [model]` | Show model information | `ollama show qwen2.5-coder:32b` |
| `ollama --version` | Show Ollama version | `ollama --version` |
| `ollama help` | Show help | `ollama help` |

### Understanding Model Names

Model names in Ollama follow this format:
```
[model-name]:[tag]
```

Examples:
- `qwen2.5-coder:32b` - Qwen 2.5 Coder, 32 billion parameters
- `qwen2.5-coder:7b` - Qwen 2.5 Coder, 7 billion parameters
- `llama3.3:70b` - Llama 3.3, 70 billion parameters

If you omit the tag, Ollama uses the default (usually the latest or recommended version):
- `ollama run qwen2.5-coder` (will use default tag)

---

## Installing Qwen2.5-Coder 32B

### Step 1: Open Command Prompt

1. Press `Windows Key`
2. Type: `cmd`
3. Click on **Command Prompt**
4. You should see a window with a prompt like:
   ```
   C:\Users\[YourUsername]>
   ```

### Step 2: Check Current Models (Optional)

1. Type:
   ```
   ollama list
   ```
2. Press `Enter`
3. You'll likely see:
   ```
   NAME    ID    SIZE    MODIFIED
   ```
   (Empty list if this is your first time)

### Step 3: Initiate Model Download

1. Type exactly:
   ```
   ollama pull qwen2.5-coder:32b
   ```
2. Press `Enter`
3. The download will begin immediately

### Step 4: Monitor Download Progress

You'll see output like:
```
pulling manifest
pulling 8934d96d3226... 100% ████████████████ 19 GB
pulling 8ab4849b038c... 100% ████████████████ 1.5 KB
pulling 577073ffcc6c... 100% ████████████████ 11 KB
pulling ad70a9e5f0a4... 100% ████████████████ 483 B
verifying sha256 digest
writing manifest
success
```

**What's happening**:
- **pulling manifest**: Downloading model metadata
- **pulling [hash]**: Downloading model components (weights, config files)
- **Main file**: ~19GB (this takes the longest)
- **verifying sha256 digest**: Checking file integrity
- **success**: Download and verification complete

**Download Time Estimates**:
- **Fast connection (500+ Mbps)**: 5-10 minutes
- **Medium connection (100-500 Mbps)**: 15-30 minutes
- **Slower connection (50-100 Mbps)**: 30-60 minutes

### Step 5: Wait for Download to Complete

1. **Do NOT close the Command Prompt window** while downloading
2. **Do NOT press Ctrl+C** (this cancels the download)
3. The progress bars will fill as files download
4. You can minimize the window and do other work
5. Your internet connection must remain stable

### Step 6: Handle Download Interruptions (if needed)

**If download is interrupted**:
1. Simply run the same command again:
   ```
   ollama pull qwen2.5-coder:32b
   ```
2. Ollama will resume from where it left off (it doesn't re-download completed parts)

### Step 7: Verify Download Success

1. After you see "success", type:
   ```
   ollama list
   ```
2. Press `Enter`
3. You should see:
   ```
   NAME                    ID              SIZE      MODIFIED
   qwen2.5-coder:32b       abc123def456    19 GB     X minutes ago
   ```
   (The ID and exact size may vary slightly)

### Step 8: Check Model Location

1. Open **File Explorer** (`Windows Key + E`)
2. In the address bar, paste:
   ```
   %USERPROFILE%\.ollama\models
   ```
3. Press `Enter`
4. You'll see folders:
   - `blobs` (contains the actual model data)
   - `manifests` (contains model metadata)
5. The model files are stored here permanently

### Step 9: Check Model Information

1. In Command Prompt, type:
   ```
   ollama show qwen2.5-coder:32b
   ```
2. Press `Enter`
3. You'll see detailed model information:
   ```
   Model
     arch: qwen2
     parameters: 32.5B
     context length: 32768
     embedding length: 5120
     quantization: Q4_K_M
   
   Parameters
     stop: "<|im_end|>"
     stop: "<|endoftext|>"
   
   License
     ...
   ```

---

## Using Qwen2.5-Coder 32B

### Method 1: Interactive Chat Mode (Recommended for Beginners)

#### Step 1: Start Interactive Chat

1. In Command Prompt, type:
   ```
   ollama run qwen2.5-coder:32b
   ```
2. Press `Enter`
3. **First time only**: This may take 15-30 seconds to load the model into memory
4. **GPU users**: You'll see your GPU usage spike in Task Manager
5. You'll see a prompt:
   ```
   >>> Send a message (/? for help)
   ```

#### Step 2: Send Your First Message

1. Type a coding question, for example:
   ```
   Write a Python function to calculate fibonacci numbers
   ```
2. Press `Enter`
3. The model will generate a response
4. **First response** may take 5-10 seconds as the model initializes
5. **Subsequent responses** will be faster (1-3 seconds typically)

#### Step 3: Continue the Conversation

1. After the model responds, you'll see the `>>>` prompt again
2. Type your next message
3. The model remembers the conversation context
4. Example:
   ```
   >>> Write a Python function to calculate fibonacci numbers
   
   [Model responds with code]
   
   >>> Now add memoization to optimize it
   
   [Model responds with optimized version]
   
   >>> Add type hints and docstrings
   
   [Model adds annotations]
   ```

#### Step 4: Use Chat Commands

While in chat mode, you can use these commands:

| Command | Action | Example |
|---------|--------|---------|
| `/bye` | Exit chat | `/bye` |
| `/clear` | Clear conversation history | `/clear` |
| `/help` or `/?` | Show help | `/help` |
| `/show` | Show current model info | `/show` |
| `/load <model>` | Switch to different model | `/load llama3.3` |

**Example session**:
```
>>> Write a hello world in Python
[Model responds]

>>> /clear
cleared conversation

>>> Write a hello world in Java
[Model responds without Python context]

>>> /bye
```

#### Step 5: Exit Chat Mode

1. Type: `/bye`
2. Press `Enter`
3. Or press `Ctrl + D`
4. You'll return to the normal command prompt

### Method 2: Single-Shot Commands (No Interactive Mode)

If you want a quick answer without entering chat mode:

1. Use this format:
   ```
   ollama run qwen2.5-coder:32b "Your question here"
   ```

2. Example:
   ```
   ollama run qwen2.5-coder:32b "Write a Python function to reverse a string"
   ```

3. The model will:
   - Load into memory
   - Generate a response
   - Print the response
   - Exit automatically

4. Useful for scripting or one-off questions

### Method 3: Using the API (Advanced)

#### PowerShell API Example

1. Open **PowerShell** (press `Windows Key`, type `powershell`, press `Enter`)

2. Send a simple request:
   ```powershell
   $body = @{
       model = "qwen2.5-coder:32b"
       prompt = "Write a Python function to sort a list"
       stream = $false
   } | ConvertTo-Json

   $response = Invoke-RestMethod -Uri http://localhost:11434/api/generate -Method Post -Body $body -ContentType "application/json"
   
   Write-Host $response.response
   ```

3. Press `Enter` after each line

4. The model's response will be printed

#### Python API Example

1. First, install the requests library (if not already installed):
   ```
   pip install requests
   ```

2. Create a file called `test_ollama.py`:

```python
import requests
import json

def ask_qwen(prompt):
    """Send a prompt to Qwen2.5-Coder and get response"""
    
    url = "http://localhost:11434/api/generate"
    
    payload = {
        "model": "qwen2.5-coder:32b",
        "prompt": prompt,
        "stream": False
    }
    
    response = requests.post(url, json=payload)
    
    if response.status_code == 200:
        result = response.json()
        return result['response']
    else:
        return f"Error: {response.status_code}"

# Example usage
if __name__ == "__main__":
    question = "Write a Python function to check if a number is prime"
    answer = ask_qwen(question)
    print(answer)
```

3. Run it:
   ```
   python test_ollama.py
   ```

#### Streaming Response Example (Python)

For real-time streaming (like ChatGPT's typing effect):

```python
import requests
import json

def ask_qwen_streaming(prompt):
    """Stream response from Qwen2.5-Coder"""
    
    url = "http://localhost:11434/api/generate"
    
    payload = {
        "model": "qwen2.5-coder:32b",
        "prompt": prompt,
        "stream": True  # Enable streaming
    }
    
    response = requests.post(url, json=payload, stream=True)
    
    for line in response.iter_lines():
        if line:
            chunk = json.loads(line)
            if not chunk.get('done'):
                print(chunk['response'], end='', flush=True)
    
    print()  # New line at end

# Example usage
if __name__ == "__main__":
    question = "Write a Python function to calculate factorial"
    ask_qwen_streaming(question)
```

### Method 4: Chat History API (For Multi-Turn Conversations)

```python
import requests
import json

def chat_with_history(messages):
    """
    Chat with conversation history
    
    messages format:
    [
        {"role": "user", "content": "First question"},
        {"role": "assistant", "content": "First answer"},
        {"role": "user", "content": "Follow-up question"}
    ]
    """
    
    url = "http://localhost:11434/api/chat"
    
    payload = {
        "model": "qwen2.5-coder:32b",
        "messages": messages,
        "stream": False
    }
    
    response = requests.post(url, json=payload)
    
    if response.status_code == 200:
        result = response.json()
        return result['message']['content']
    else:
        return f"Error: {response.status_code}"

# Example usage
if __name__ == "__main__":
    conversation = [
        {"role": "user", "content": "Write a Python class for a binary tree"},
        {"role": "assistant", "content": "[Previous model response would go here]"},
        {"role": "user", "content": "Now add a method to traverse it in-order"}
    ]
    
    response = chat_with_history(conversation)
    print(response)
```

---

## Advanced Configuration

### Configuring GPU Usage

#### Check GPU is Being Used

1. **Method 1: Task Manager**
   - Press `Ctrl + Shift + Esc` to open Task Manager
   - Click the **Performance** tab
   - Click on **GPU 0** (your RTX 4070 Ti)
   - Run a query to the model
   - Watch the **3D** and **CUDA** graphs spike
   - You should see high utilization during inference

2. **Method 2: nvidia-smi Command**
   - Open Command Prompt
   - Type: `nvidia-smi`
   - Press `Enter`
   - You'll see GPU stats:
     ```
     +-----------------------------------------------------------------------------+
     | NVIDIA-SMI 535.xx.xx    Driver Version: 535.xx.xx    CUDA Version: 12.x   |
     |-------------------------------+----------------------+----------------------+
     | GPU  Name            TCC/WDDM | Bus-Id        Disp.A | Volatile Uncorr. ECC |
     | Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
     |===============================+======================+======================|
     |   0  NVIDIA GeForce ... WDDM  | 00000000:01:00.0  On |                  N/A |
     | 30%   45C    P8    15W / 285W |   1234MiB / 16384MiB |      0%      Default |
     +-------------------------------+----------------------+----------------------+
     ```
   - Run a model query in another window
   - Run `nvidia-smi` again to see memory usage increase

3. **Method 3: Continuous Monitoring**
   - In Command Prompt, type:
     ```
     nvidia-smi -l 1
     ```
   - This updates every 1 second
   - Keep this window open while using the model
   - Press `Ctrl + C` to stop

#### Ensure GPU Acceleration is Active

Ollama automatically uses CUDA if available. To verify:

1. When you first run a model, look for log messages mentioning GPU
2. In Task Manager, GPU usage should spike during inference
3. If GPU isn't being used, ensure:
   - NVIDIA drivers are up to date
   - CUDA is properly installed (Ollama includes this)
   - No other application is monopolizing the GPU

### Adjusting Context Window

The context window determines how much conversation history the model remembers.

#### Default Context

```bash
ollama run qwen2.5-coder:32b
```
- Default: Usually 2048-4096 tokens
- Sufficient for most conversations

#### Larger Context (Recommended for Your RAM)

```bash
ollama run qwen2.5-coder:32b --ctx-size 8192
```
- 8192 tokens: Good balance for complex conversations
- Uses more RAM but you have plenty

#### Maximum Context

```bash
ollama run qwen2.5-coder:32b --ctx-size 32768
```
- 32768 tokens: Maximum for this model
- Use for very long code reviews or complex projects
- Your 128GB RAM can handle this easily

#### API Context Setting

In Python:
```python
payload = {
    "model": "qwen2.5-coder:32b",
    "prompt": "Your prompt here",
    "stream": False,
    "options": {
        "num_ctx": 8192  # Set context window
    }
}
```

### Creating Custom Model Configurations (Modelfile)

You can create a customized version of the model with your preferred settings.

#### Step 1: Create a Modelfile

1. Open Notepad or your favorite text editor
2. Create a new file called `Modelfile` (no extension)
3. Add this content:

```modelfile
FROM qwen2.5-coder:32b

# Set temperature (creativity level, 0.0 = deterministic, 1.0 = creative)
PARAMETER temperature 0.7

# Set context window
PARAMETER num_ctx 8192

# Set top_p (nucleus sampling)
PARAMETER top_p 0.9

# Set top_k (limits vocabulary)
PARAMETER top_k 40

# Set number of GPU layers (99 = use GPU as much as possible)
PARAMETER num_gpu 99

# Set number of CPU threads
PARAMETER num_thread 24

# Custom system message
SYSTEM You are an expert programmer specializing in writing clean, efficient, well-documented code. Always include type hints, docstrings, and error handling.
```

#### Step 2: Create Your Custom Model

1. Save the Modelfile to a location (e.g., `C:\Users\[YourUsername]\Documents\Modelfile`)
2. Open Command Prompt
3. Navigate to that directory:
   ```
   cd C:\Users\[YourUsername]\Documents
   ```
4. Create the custom model:
   ```
   ollama create my-qwen-coder -f Modelfile
   ```
5. You'll see:
   ```
   transferring model data
   creating model
   success
   ```

#### Step 3: Use Your Custom Model

```bash
ollama run my-qwen-coder
```

Now all your custom settings are applied automatically!

#### Step 4: List Custom Models

```bash
ollama list
```

You'll see both:
- `qwen2.5-coder:32b` (original)
- `my-qwen-coder:latest` (your custom version)

### Environment Variables

You can set environment variables to control Ollama's behavior.

#### Temporary (Current Session Only)

In Command Prompt:
```cmd
set OLLAMA_NUM_GPU=99
set OLLAMA_KEEP_ALIVE=24h
set OLLAMA_MAX_LOADED_MODELS=2
ollama run qwen2.5-coder:32b
```

In PowerShell:
```powershell
$env:OLLAMA_NUM_GPU=99
$env:OLLAMA_KEEP_ALIVE="24h"
$env:OLLAMA_MAX_LOADED_MODELS=2
ollama run qwen2.5-coder:32b
```

#### Permanent (System-Wide)

1. Press `Windows Key`
2. Type: `environment variables`
3. Click **Edit the system environment variables**
4. Click **Environment Variables** button
5. Under **System variables** (or **User variables**), click **New**
6. Add these variables:

| Variable Name | Value | Purpose |
|---------------|-------|---------|
| `OLLAMA_NUM_GPU` | `99` | Use maximum GPU layers |
| `OLLAMA_KEEP_ALIVE` | `24h` | Keep model in memory for 24 hours |
| `OLLAMA_MAX_LOADED_MODELS` | `2` | Allow 2 models in memory simultaneously |
| `OLLAMA_HOST` | `127.0.0.1:11434` | API server address (default) |
| `OLLAMA_MODELS` | `D:\.ollama\models` | Custom model storage location (optional) |

7. Click **OK** on all dialogs
8. Restart Command Prompt for changes to take effect

#### Important Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `OLLAMA_NUM_GPU` | Auto | Number of GPU layers (99 = max) |
| `OLLAMA_KEEP_ALIVE` | `5m` | How long to keep model in memory |
| `OLLAMA_MAX_LOADED_MODELS` | `1` | Max models kept in memory |
| `OLLAMA_NUM_PARALLEL` | `1` | Parallel request processing |
| `OLLAMA_MAX_QUEUE` | `512` | Max queued requests |
| `OLLAMA_DEBUG` | `false` | Enable debug logging |
| `OLLAMA_FLASH_ATTENTION` | `false` | Use flash attention (experimental) |
| `OLLAMA_HOST` | `127.0.0.1:11434` | Server bind address |
| `OLLAMA_ORIGINS` | `*` | CORS allowed origins |
| `OLLAMA_MODELS` | `~/.ollama/models` | Model storage directory |

### Performance Tuning for Your Hardware

Given your specs (128GB RAM, RTX 4070 Ti 16GB, 24 cores):

#### Optimal Settings

1. **Environment Variables**:
   ```
   OLLAMA_NUM_GPU=99
   OLLAMA_KEEP_ALIVE=24h
   OLLAMA_MAX_LOADED_MODELS=2
   ```

2. **Modelfile Parameters**:
   ```
   PARAMETER num_gpu 99
   PARAMETER num_thread 24
   PARAMETER num_ctx 8192
   ```

3. **Runtime Flags**:
   ```bash
   ollama run qwen2.5-coder:32b --ctx-size 8192
   ```

#### Expected Performance

With your hardware:
- **Model load time**: 3-5 seconds (first run)
- **Response latency**: 100-500ms (time to first token)
- **Generation speed**: 30-60 tokens/second
- **VRAM usage**: 14-16GB (nearly full GPU utilization)
- **RAM usage**: 20-25GB (model + context)

---

## Troubleshooting

### Common Issues and Solutions

#### Issue 1: "ollama: command not found" or "ollama is not recognized"

**Symptoms**:
```
'ollama' is not recognized as an internal or external command,
operable program or batch file.
```

**Solutions**:

1. **Verify Installation**:
   - Check if Ollama is installed: Look for `C:\Users\[YourUsername]\AppData\Local\Programs\Ollama\ollama.exe`
   - If not found, reinstall Ollama

2. **Restart Command Prompt**:
   - Close all Command Prompt windows
   - Open a new Command Prompt
   - Try again

3. **Manually Add to PATH**:
   - Press `Windows Key`
   - Type: `environment variables`
   - Click **Edit the system environment variables**
   - Click **Environment Variables**
   - Under **User variables**, select **Path**
   - Click **Edit**
   - Click **New**
   - Add: `C:\Users\[YourUsername]\AppData\Local\Programs\Ollama`
   - Click **OK** on all dialogs
   - Restart Command Prompt

4. **Use Full Path**:
   - Instead of `ollama`, use:
     ```
     C:\Users\[YourUsername]\AppData\Local\Programs\Ollama\ollama.exe run qwen2.5-coder:32b
     ```

#### Issue 2: Download Interrupted or Failed

**Symptoms**:
- Download stops partway through
- Error messages during download
- Connection timeout

**Solutions**:

1. **Resume Download**:
   - Simply run the same `ollama pull` command again
   - Ollama automatically resumes from where it left off

2. **Check Internet Connection**:
   - Ensure stable internet
   - Try switching networks if possible
   - Disable VPN temporarily (some VPNs cause issues)

3. **Check Disk Space**:
   - Ensure you have enough free space (25GB+)
   - Run: `ollama list` to see partially downloaded models
   - Remove incomplete downloads: `ollama rm qwen2.5-coder:32b`
   - Try downloading again

4. **Firewall/Antivirus**:
   - Temporarily disable firewall
   - Add Ollama to antivirus exceptions
   - Check if corporate firewall is blocking

#### Issue 3: Model Runs Very Slowly

**Symptoms**:
- Responses take 10+ seconds
- Generation is slower than expected
- High CPU usage but low GPU usage

**Solutions**:

1. **Verify GPU is Being Used**:
   - Open Task Manager → Performance → GPU
   - Run a query
   - GPU usage should spike
   - If GPU isn't being used:
     - Update NVIDIA drivers
     - Restart computer
     - Reinstall Ollama

2. **Check for Other GPU Applications**:
   - Close any games, video editors, or ML applications
   - These can monopolize GPU resources

3. **Increase GPU Layers**:
   - Set environment variable: `OLLAMA_NUM_GPU=99`
   - Or use Modelfile with `PARAMETER num_gpu 99`

4. **Reduce Context Window**:
   - Large context uses more memory
   - Try: `ollama run qwen2.5-coder:32b --ctx-size 2048`

5. **Check RAM Usage**:
   - Open Task Manager → Performance → Memory
   - If RAM is maxed out, close other applications

#### Issue 4: "Error: model not found"

**Symptoms**:
```
Error: model 'qwen2.5-coder:32b' not found
```

**Solutions**:

1. **Check Model Name**:
   - Verify exact spelling: `qwen2.5-coder:32b`
   - Check installed models: `ollama list`

2. **Pull Model First**:
   ```
   ollama pull qwen2.5-coder:32b
   ```

3. **Check Model Exists on Ollama Library**:
   - Visit: https://ollama.com/library
   - Search for "qwen2.5-coder"
   - Verify the tag `:32b` exists

#### Issue 5: Out of Memory Errors

**Symptoms**:
```
Error: out of memory
```

**Solutions**:

1. **Close Other Applications**:
   - Close browsers with many tabs
   - Close other memory-intensive programs

2. **Use Smaller Context**:
   ```
   ollama run qwen2.5-coder:32b --ctx-size 2048
   ```

3. **Try Smaller Model**:
   ```
   ollama run qwen2.5-coder:7b
   ```

4. **Check Available RAM**:
   - Press `Ctrl + Shift + Esc`
   - Look at Memory usage
   - You should have 100GB+ free with your 128GB

#### Issue 6: API Connection Refused

**Symptoms**:
```
Error: connection refused
```

**Solutions**:

1. **Check Ollama Service is Running**:
   - Look for Ollama icon in system tray
   - If not there, run: `ollama serve` in Command Prompt

2. **Verify Port 11434**:
   - In browser, go to: http://localhost:11434
   - Should see "Ollama is running"

3. **Check Firewall**:
   - Windows Firewall may be blocking
   - Add exception for Ollama

4. **Restart Ollama Service**:
   - Close Ollama from system tray
   - Run: `ollama serve` in Command Prompt

#### Issue 7: Model Responses Are Gibberish or Poor Quality

**Symptoms**:
- Nonsensical outputs
- Repetitive text
- Incomplete responses

**Solutions**:

1. **Verify Model Downloaded Correctly**:
   ```
   ollama rm qwen2.5-coder:32b
   ollama pull qwen2.5-coder:32b
   ```

2. **Adjust Temperature**:
   - Lower temperature for more deterministic output
   - Create Modelfile with: `PARAMETER temperature 0.5`

3. **Check Prompt Quality**:
   - Be more specific in your questions
   - Provide context and examples

4. **Clear Conversation**:
   - In chat mode, type: `/clear`
   - Start fresh conversation

#### Issue 8: GPU Not Detected

**Symptoms**:
- Model runs on CPU only
- Task Manager shows no GPU usage
- Very slow performance

**Solutions**:

1. **Update NVIDIA Drivers**:
   - Download latest from nvidia.com
   - Install and restart

2. **Verify GPU in Device Manager**:
   - Press `Windows Key + X`
   - Click Device Manager
   - Check Display adapters → NVIDIA GeForce RTX 4070 Ti

3. **Check CUDA Installation**:
   - Ollama includes CUDA, but verify:
   - In Command Prompt: `nvidia-smi`
   - Should show CUDA version

4. **Reinstall Ollama**:
   - Completely uninstall
   - Restart computer
   - Reinstall fresh

---

## Best Practices

### Effective Prompting for Code Generation

#### Be Specific and Detailed

**Poor prompt**:
```
Write a function
```

**Good prompt**:
```
Write a Python function called 'calculate_average' that:
- Takes a list of numbers as input
- Returns the average as a float
- Handles empty lists by returning 0
- Includes type hints
- Includes a docstring with examples
```

#### Provide Context

**Poor prompt**:
```
Fix this bug
```

**Good prompt**:
```
I have a Python function that's supposed to parse JSON but crashes on malformed input.
Here's the code: [paste code]
The error message is: [paste error]
How can I add proper error handling?
```

#### Use Examples

**Good prompt**:
```
Write a function to validate email addresses.
Valid examples: user@example.com, test.user@domain.co.uk
Invalid examples: user@, @domain.com, user space@domain.com
```

#### Request Explanations

**Good prompt**:
```
Write a binary search algorithm in Python and explain how it works step-by-step
```

#### Iterate and Refine

**Conversation flow**:
```
You: Write a function to sort a list

Model: [provides basic sort function]

You: Now make it work with custom comparison functions

Model: [adds comparator parameter]

You: Add type hints and handle edge cases

Model: [improves code]
```

### Managing Multiple Models

#### Installing Multiple Models

```bash
# Install various models for different purposes
ollama pull qwen2.5-coder:32b    # Best for coding
ollama pull qwen2.5-coder:7b     # Faster alternative
ollama pull llama3.3:70b         # General purpose
ollama pull codellama:13b        # Another coding option
```

#### Listing All Models

```bash
ollama list
```

Output:
```
NAME                    ID              SIZE      MODIFIED
qwen2.5-coder:32b       abc123def456    19 GB     2 hours ago
qwen2.5-coder:7b        def789ghi012    4.1 GB    1 day ago
llama3.3:70b            ghi345jkl678    39 GB     3 days ago
codellama:13b           jkl901mno234    7.4 GB    1 week ago
```

#### Switching Between Models

In interactive mode:
```
>>> /load qwen2.5-coder:7b
Loading model qwen2.5-coder:7b...
>>> Ask your question here
```

Or start directly:
```bash
ollama run qwen2.5-coder:7b
```

#### Removing Unused Models

```bash
# Remove a specific model
ollama rm codellama:13b

# Check space freed
ollama list
```

### Keeping Models Updated

#### Check for Updates

Ollama doesn't auto-update models. To get the latest version:

```bash
# Re-pull the model
ollama pull qwen2.5-coder:32b
```

This downloads only changed parts (usually small).

#### Verify Model Version

```bash
ollama show qwen2.5-coder:32b
```

Look for version information in the output.

### Memory Management

#### Keep Model in Memory

By default, models unload after 5 minutes of inactivity.

To keep in memory longer:
```bash
# Set to 24 hours
set OLLAMA_KEEP_ALIVE=24h
ollama run qwen2.5-coder:32b
```

Or permanently via environment variables.

#### Load Multiple Models

With your 128GB RAM:
```bash
set OLLAMA_MAX_LOADED_MODELS=3
```

Then run multiple models:
```bash
# Terminal 1
ollama run qwen2.5-coder:32b

# Terminal 2
ollama run llama3.3:70b
```

Both stay in memory for instant switching.

### Backup and Migration

#### Backup Models

Models are stored in: `C:\Users\[YourUsername]\.ollama\models`

To backup:
1. Copy the entire `.ollama` folder to external drive
2. Or use cloud backup (Dropbox, OneDrive, etc.)
3. This preserves all downloaded models

#### Migrate to New Computer

1. On old computer: Copy `C:\Users\[YourUsername]\.ollama` folder
2. On new computer: 
   - Install Ollama
   - Replace `C:\Users\[YourUsername]\.ollama` with copied folder
   - Run `ollama list` to verify

#### Change Model Storage Location

1. Set environment variable:
   ```
   OLLAMA_MODELS=D:\.ollama\models
   ```
2. Restart Ollama service
3. Models will now download to D: drive

### Security Considerations

#### Network Security

By default, Ollama only listens on localhost (127.0.0.1).

To allow remote access (BE CAREFUL):
```bash
set OLLAMA_HOST=0.0.0.0:11434
ollama serve
```

**Warning**: This allows anyone on your network to use your Ollama instance.

#### Firewall Rules

If you want to block Ollama from internet (though it doesn't phone home):

1. Press `Windows Key`
2. Type: `firewall`
3. Click **Windows Defender Firewall with Advanced Security**
4. Click **Outbound Rules** → **New Rule**
5. Select **Program** → Next
6. Browse to: `C:\Users\[YourUsername]\AppData\Local\Programs\Ollama\ollama.exe`
7. Select **Block the connection**
8. Apply to all profiles
9. Name it "Block Ollama Outbound"

#### Data Privacy

All data is processed locally:
- No data sent to external servers
- Model runs entirely on your machine
- Conversation history stored locally only
- Safe for sensitive/proprietary code

---

## Uninstallation

### Complete Removal of Ollama

#### Step 1: Stop Ollama Service

1. Look for Ollama icon in system tray
2. Right-click the icon
3. Select **Quit Ollama**

Or in Command Prompt:
```bash
taskkill /F /IM ollama.exe
```

#### Step 2: Uninstall via Windows Settings

1. Press `Windows Key + I` (opens Settings)
2. Click **Apps**
3. Click **Installed apps** (or **Apps & features** on Windows 10)
4. Search for "Ollama"
5. Click the three dots (•••) next to Ollama
6. Click **Uninstall**
7. Confirm the uninstallation
8. Wait for process to complete

#### Step 3: Remove Model Data (Optional)

The uninstaller doesn't remove downloaded models. To fully clean up:

1. Open File Explorer
2. Navigate to: `C:\Users\[YourUsername]\.ollama`
3. Delete the entire `.ollama` folder
4. This frees up all space used by models (19GB+ for Qwen2.5-Coder)

#### Step 4: Remove Environment Variables (if set)

If you set permanent environment variables:

1. Press `Windows Key`
2. Type: `environment variables`
3. Click **Edit the system environment variables**
4. Click **Environment Variables**
5. Remove any Ollama-related variables:
   - `OLLAMA_NUM_GPU`
   - `OLLAMA_KEEP_ALIVE`
   - `OLLAMA_MAX_LOADED_MODELS`
   - etc.
6. Click **OK**

#### Step 5: Remove from PATH (if manually added)

1. In Environment Variables dialog
2. Select **Path** under User variables
3. Click **Edit**
4. Find and select: `C:\Users\[YourUsername]\AppData\Local\Programs\Ollama`
5. Click **Delete**
6. Click **OK** on all dialogs

#### Step 6: Verify Removal

1. Open Command Prompt
2. Type: `ollama --version`
3. You should see: `'ollama' is not recognized...`
4. Check folders are gone:
   - `C:\Users\[YourUsername]\AppData\Local\Programs\Ollama` (should not exist)
   - `C:\Users\[YourUsername]\.ollama` (should not exist if you deleted it)

### Removing Only Specific Models

To remove just one model without uninstalling Ollama:

```bash
# List models
ollama list

# Remove specific model
ollama rm qwen2.5-coder:32b

# Verify removal
ollama list
```

This frees up disk space while keeping Ollama installed.

---

## Additional Resources

### Official Documentation

- **Ollama Website**: https://ollama.com
- **Ollama GitHub**: https://github.com/ollama/ollama
- **Model Library**: https://ollama.com/library
- **API Documentation**: https://github.com/ollama/ollama/blob/main/docs/api.md

### Community Resources

- **Ollama Discord**: https://discord.gg/ollama
- **Reddit**: r/ollama
- **GitHub Issues**: Report bugs or request features

### Qwen2.5-Coder Resources

- **Model Page**: https://ollama.com/library/qwen2.5-coder
- **Qwen GitHub**: https://github.com/QwenLM/Qwen2.5-Coder
- **Model Card**: Details on training, capabilities, limitations

### Learning Resources

- **Prompt Engineering Guide**: https://www.promptingguide.ai
- **LLM Basics**: Understanding how language models work
- **API Integration Examples**: GitHub repositories with sample code

---

## Quick Reference Card

### Essential Commands

```bash
# Check version
ollama --version

# List models
ollama list

# Download model
ollama pull qwen2.5-coder:32b

# Run model (interactive)
ollama run qwen2.5-coder:32b

# Run with custom context
ollama run qwen2.5-coder:32b --ctx-size 8192

# Show model info
ollama show qwen2.5-coder:32b

# Remove model
ollama rm qwen2.5-coder:32b

# Check running models
ollama ps

# Start Ollama server
ollama serve
```

### Chat Mode Commands

```
>>> /help      # Show help
>>> /clear     # Clear conversation
>>> /show      # Show model info
>>> /load <model>  # Switch model
>>> /bye       # Exit
```

### API Endpoints

```
GET  http://localhost:11434/         # Health check
POST http://localhost:11434/api/generate  # Generate completion
POST http://localhost:11434/api/chat      # Chat completion
POST http://localhost:11434/api/pull      # Pull model
GET  http://localhost:11434/api/tags      # List models
```

### File Locations

```
Ollama executable:  C:\Users\[User]\AppData\Local\Programs\Ollama\ollama.exe
Model storage:      C:\Users\[User]\.ollama\models
```

### Common Issues Quick Fix

| Issue | Quick Fix |
|-------|-----------|
| Command not found | Restart Command Prompt |
| Download failed | Run `ollama pull` again |
| Slow performance | Check GPU usage in Task Manager |
| Out of memory | Close other apps or use smaller context |
| API connection refused | Run `ollama serve` |

---

## Conclusion

You now have a complete setup for running Qwen2.5-Coder 32B locally on your Windows machine. This guide covered:

✅ Installing Ollama
✅ Downloading and running Qwen2.5-Coder 32B
✅ Using the model in various ways (CLI, API, scripts)
✅ Advanced configuration and optimization
✅ Troubleshooting common issues
✅ Best practices for effective use

### Next Steps

1. **Experiment**: Try different prompts and coding tasks
2. **Explore**: Test other models for different purposes
3. **Integrate**: Build the model into your development workflow
4. **Optimize**: Fine-tune settings for your specific use cases

### Getting Help

If you encounter issues not covered in this guide:
- Check Ollama GitHub Issues
- Ask in Ollama Discord community
- Search for similar problems online
- Review the official documentation

---

**Happy coding with your local AI assistant! 🚀**

---

*Last Updated: January 2026*
*Ollama Version: 0.x.x*
*Qwen2.5-Coder Version: 32B*