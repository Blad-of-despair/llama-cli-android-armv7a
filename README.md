# llama-cli & llama-server for 32-bit ARM (armeabi-v7a) Android / Termux

Precompiled standalone binaries of **`llama-cli`** and **`llama-server`** built from [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) for Android / Termux on 32-bit ARM (`armeabi-v7a`).

Host an LLM directly on your Android phone and interact with it via CLI or use `llama-server` as an OpenAI-compatible API server accessible from your laptop, desktop, tablet, or other devices on your local Wi-Fi network!

---

## 🛠️ Build Specifications

- **Target Architecture**: 32-bit ARM (`armeabi-v7a`) with ARM NEON instructions enabled
- **Toolchain**: Android NDK `r26d`
- **Minimum Android API Level**: `android-24` (Android 7.0 Nougat and newer)
- **Backend**: CPU-only (`ggml-cpu`)
- **Linkage**: Statically linked C/C++ runtime (only links against standard Android bionic libraries: `libc.so`, `libm.so`, `libdl.so`)
- **Flags**:
  - `ANDROID_ABI=armeabi-v7a`
  - `ANDROID_PLATFORM=android-24`
  - `GGML_OPENMP=OFF` (avoids OpenMP runtime overhead and thread synchronization stalls on 32-bit cores)
  - `GGML_LLAMAFILE=OFF`

---

## 🔒 Verification & Checksums

### `llama-cli` (Command-line Interface)
| File | SHA-256 Checksum |
| :--- | :--- |
| **`llama-cli`** (Extracted binary) | `40413918ddf923261449fc6cb79b1e570bbc974feb270e6a6dfcb13e2c9b8dc0` |
| **`llama-cli-android-armv7a.zip`** (Release archive) | `79bffde486b5eb1a9de89dcd31ca45892d41298e264cff8ec9474538fd04f68a` |

### `llama-server` (HTTP / OpenAI-compatible Web Server)
| File | SHA-256 Checksum |
| :--- | :--- |
| **`llama-server`** (Extracted binary) | `1d15cf6489dcb0a6fc3735b0a1cc1c1afa092272a19934134964530d5bdbf065` |
| **`llama-server-android-armv7a.zip`** (Release archive) | `5dfd0dc514340c81a56c8c084a19f47f0bd636c840b3db1c09462319e9b8724f` |

---

## 📱 Termux Installation & Setup

Open Termux on your Android device and install prerequisites:

```bash
pkg update && pkg install -y unzip wget
```

### Option A: Running `llama-cli` (Direct Terminal Chat)

```bash
# 1. Download & extract
wget https://github.com/Blad-of-despair/llama-cli-android-armv7a/releases/download/v1.0.0-armv7a/llama-cli-android-armv7a.zip
unzip llama-cli-android-armv7a.zip
chmod +x llama-cli

# 2. Run a model
./llama-cli \
  -m model.gguf \
  -p "Hello, tell me a short joke." \
  -n 128 \
  -c 1024 \
  -t 4
```

---

### Option B: Running `llama-server` (Host Locally on Phone & Access on Network)

With `llama-server`, your phone turns into an AI server providing:
- Built-in web chat UI accessible via browser
- OpenAI-compatible `/v1/chat/completions` API endpoint

#### 1. Download and Extract `llama-server`

```bash
wget https://github.com/Blad-of-despair/llama-cli-android-armv7a/releases/download/v1.0.0-armv7a/llama-server-android-armv7a.zip
unzip llama-server-android-armv7a.zip
chmod +x llama-server
```

#### 2. Find Your Phone's Local IP Address

In Termux:
```bash
ifconfig | grep inet
# Or: ip addr show
# Look for your wlan0 IP, e.g., 192.168.1.50
```

#### 3. Start the Server

```bash
./llama-server \
  -m model.gguf \
  --host 0.0.0.0 \
  --port 8080 \
  -c 1024 \
  -t 4
```

- `--host 0.0.0.0`: Binds to all interfaces so other devices on Wi-Fi can connect.
- `--port 8080`: Listening port.
- `-c 1024`: Restricts context window to fit within 32-bit addressable virtual memory.
- `-t 4`: 4 inference threads.

#### 4. Access from Laptop or Other Devices

- **In a Web Browser**: Navigate to `http://<PHONE_IP>:8080` (e.g., `http://192.168.1.50:8080`) to use the built-in web UI.
- **In Python / OpenAI SDK on Laptop**:
  ```python
  from openai import OpenAI

  client = OpenAI(
      base_url="http://192.168.1.50:8080/v1",
      api_key="not-needed"
  )

  response = client.chat.completions.create(
      model="local-model",
      messages=[{"role": "user", "content": "Hello from my laptop!"}]
  )
  print(response.choices[0].message.content)
  ```
- **In cURL**:
  ```bash
  curl http://192.168.1.50:8080/v1/chat/completions \
    -H "Content-Type: application/json" \
    -d '{
      "messages": [{"role": "user", "content": "Hello!"}],
      "temperature": 0.7
    }'
  ```

---

## 💡 Recommended Model Sizes for 32-bit / 4GB RAM Devices

Due to the 32-bit architecture memory address space (~2 to 3 GB virtual memory cap per process):

- **Recommended**: **0.5B to 1.5B** parameters (e.g., `Qwen2.5-0.5B-Instruct-Q4_K_M.gguf`, `Llama-3.2-1B-Instruct-Q4_K_M.gguf`, `LFM2.5-350M-Q4_K_M.gguf`).
- **Maximum Practical Limit**: **3B** models with 4-bit quantization (`Q4_K_M`), keeping context length `-c` small (e.g. 512–1024). Models larger than 3B will exceed 32-bit virtual memory address space.

---

## 📄 License

This distribution is licensed under the [MIT License](LICENSE), matching upstream `ggml-org/llama.cpp`.
