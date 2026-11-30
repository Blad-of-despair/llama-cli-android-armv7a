# llama-cli-android-armv7a

Precompiled 32-bit ARM (`armeabi-v7a`) standalone binary of **`llama-cli`** built from [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) for Android / Termux.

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

| File | SHA-256 Checksum |
| :--- | :--- |
| **`llama-cli`** (Extracted binary) | `40413918ddf923261449fc6cb79b1e570bbc974feb270e6a6dfcb13e2c9b8dc0` |
| **`llama-cli-android-armv7a.zip`** (Release archive) | `79bffde486b5eb1a9de89dcd31ca45892d41298e264cff8ec9474538fd04f68a` |
| Reference Zip Hash | `053b7abfe4f8ea7dfe469ce18fce55690074ca73c4cd58e8f1bc9451d2f29d0a` |

---

## 📱 Termux Installation & Quick Start

Open Termux on your Android device and run:

```bash
# 1. Install prerequisites
pkg update && pkg install -y unzip wget

# 2. Download the release archive
wget https://github.com/Blad-of-despair/llama-cli-android-armv7a/releases/download/v1.0.0-armv7a/llama-cli-android-armv7a.zip

# 3. Verify checksum
sha256sum llama-cli-android-armv7a.zip

# 4. Extract and make executable
unzip llama-cli-android-armv7a.zip
chmod +x llama-cli

# 5. Verify the binary
./llama-cli --help
```

### Running a Model Example

Run a lightweight GGUF model (e.g. Llama-3.2-1B, Qwen2.5-0.5B, or LFM2.5-350M):

```bash
./llama-cli \
  -m model.gguf \
  -p "Hello, tell me a short joke." \
  -n 128 \
  -c 1024 \
  -t 4
```

*Note: `-c 1024` restricts context size to stay within 32-bit virtual memory limits. `-t 4` uses 4 threads (recommended for quad/octa-core mobile CPUs).*

---

## 💡 Recommended Model Sizes for 32-bit / 4GB RAM Devices

Due to the 32-bit architecture memory address space (~2 to 3 GB virtual memory cap per process):

- **Recommended**: **0.5B to 1.5B** parameters (e.g., `Qwen2.5-0.5B-Instruct-Q4_K_M.gguf`, `Llama-3.2-1B-Instruct-Q4_K_M.gguf`, `LFM2.5-350M-Q4_K_M.gguf`).
- **Maximum Practical Limit**: **3B** models with aggressive 4-bit quantization (`Q4_K_M`), provided context length `-c` is kept modest (e.g., 512–1024). Models larger than 3B will exceed the 32-bit addressable virtual memory limit.

---

## 📄 License

This distribution is licensed under the [MIT License](LICENSE), matching upstream `ggml-org/llama.cpp`.
