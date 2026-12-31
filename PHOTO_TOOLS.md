# SAKI | Absolute CINEMA! — Photo tools
## Windows x64
Extract the Windows update into the existing SAKI_FULL directory. Back up SOURCE/AbsoluteCinema.cs first. Keep ICC, liblcms2-2.dll, onnxruntime.dll and onnxruntime_providers_shared.dll beside the executable. Rebuild with the existing COMPILAR_SAKI.bat. The package does not replace the base program or its other dependencies. Use a 64-bit process with Microsoft Visual C++ Redistributable x64 installed.

## Linux x86_64
Use the supplied AppImage or follow Linux/README.md. Install liblcms2-2 (liblcms2.so.2) along with Mono and the dependencies in that README. Install curl and unzip. ONNX Runtime CPU and RGB profiles are included. Models are optional downloads.

## Bottom toolbar
Use the overflow menu on narrow windows. LowProfile retains Select all and Ctrl+A.

* Color Management · ICC. Working space is sRGB. Input defaults to sRGB. Embedded ICC reads JPEG APP2 and uses available decoder metadata for PNG/TIFF. RAW development uses LibRaw, independent of the RGB input profile. Monitor and Soft Proofing apply to edited previews during this run. Gamut warning marks out-of-gamut colors in cyan when proofing. These display settings are not baked into the exported pixels.
* Import ICC accepts .icc and .icm. Import a printer CMYK profile for the actual ink and paper. Importing a CMYK profile selects it for proofing only. To export CMYK, also select the profile under TIFF 16-bit. The ordinary photo export then writes a new interleaved TIFF with the output profile embedded. RGB profiles work here too. Transparent pixels are composited onto white. An 8-bit input does not acquire additional captured detail. Choose Original format to restore normal export. Custom profiles are copied into local application data under SAKI/ICC. Transfer these profiles separately when moving sessions.
* Highlight Reconstruction requires an active RAW. Blend is the original default. Clip, Preserve and Rebuild 3–9 change the LibRaw development mode. Rebuild estimates clipped colors. Completely lost sensor detail cannot be recovered. Color input, output and RAW mode follow selection like other global edits.
## AI Upscale ▾
Open the existing up-arrow icon. AI Upscale continues to use the existing Real-ESRGAN installation. No new downloads for that command. The following tools use the active photo.
 
- AI Depth Map adjusts depth-dependent blur and focus. AI Subject Selection controls exposure of the selection or its inverse. Both maps can coexist. Saved SAKI sessions and sidecars carry their masks, so reopening an edit needs no model download.
- AI Expand extends a canvas by percentages on each side. Start at 5–10%. The original rendered area is kept. Outpainting with LaMa works best on simple textures. Large additions can be soft or inconsistent.
- AI Fill requires a painted area. Drag to paint. Right-drag to erase. With Remove and an empty prompt, automatic removal uses LaMa. To remove by prompt describe the unwanted object, for example “a person”. This text is negative conditioning. For Add / Replace, describe the desired object. It is positive conditioning. The mask determines where, the prompt guides what. This does not detect a person automatically.
- Portuguese text is accepted in UTF-8. No translation service is used. English examples can be inserted from the menu. Expect variable results, particularly with short runs or large masks. Generation on CPU may take several minutes. Use Preview to compare and uncheck it to adjust the mask. Save PNG adds a flattened sRGB copy beside the source and to the gallery. No source changes or metadata copy. The model works at 512 × 512. For masked edits, only the painted region is replaced using a crop with surrounding context.
- The first use asks before downloading, showing hosts, size and storage. Cancel discards incomplete files. Successful downloads stay on disk. Network traffic is limited to downloading the selected files. The photo, mask and prompts are processed locally. The prompt backend extracts a verified CPU binary package for each run, then deletes its temporary files. On Windows use Windows PowerShell 5.1 with Expand-Archive and the x64 Visual C++ runtime. Linux CPU binaries target glibc-compatible x86_64 systems like Ubuntu 24.04 or Debian 13. The Linux AppImage uses system curl for HTTPS and unzip for the prompt backend.
- Open models folder shows the per-user cache. Windows uses %LOCALAPPDATA%/SAKI/AI/Models and Linux uses $XDG_DATA_HOME/SAKI/AI/Models (usually ~/.local/share/SAKI/AI/Models). For manual installation, copy the exact files there with the names below. Existing AI/Models alongside the program is a secondary lookup path. The per-user copy takes priority. Back up this folder to restore on other machines. Model files are shared between operating systems. Use the corresponding engine archive on each platform. SHA-256 and file length must match. Delete a model from both locations to reclaim space.
- The prompt model is Stable Diffusion v1.5 Inpainting (CreativeML Open RAIL-M). Model information and terms: https://huggingface.co/gpustack/stable-diffusion-v1-5-inpainting-GGUF . The runtime is stable-diffusion.cpp (https://github.com/leejet/stable-diffusion.cpp), archive revision 400a530. LaMa is distributed separately by Carve. Model and engine downloads are not included in this package.
 
## PT
No Windows, extraia na raiz do SAKI_FULL e recompile pelo BAT atual. Mantenha as três DLLs, ICC e o Real-ESRGAN já instalado. No Linux, instale também curl e unzip. O menu fica no ícone AI Upscale. As ferramentas novas pedem autorização para baixar os arquivos na primeira utilização. Guarde uma cópia da pasta dos modelos para reinstalar offline.

Em AI Fill, pinte a área e use o botão direito para apagar. Para remover automaticamente, deixe o prompt vazio. Para remover por texto, descreva o elemento indesejado. Para adicionar, descreva o resultado desejado. Não há tradução automática. Os exemplos em inglês podem ser inseridos com um clique. O processamento em CPU pode levar minutos. Use a prévia antes de salvar. AI Expand e AI Fill salvam uma nova cópia PNG sem os metadados e a adicionam à sessão. As fotos originais permanecem intactas.
 
## Manual download manifest

### subject.onnx

https://github.com/danielgatis/rembg/releases/download/v0.0.0/u2netp.onnx

4574861 bytes · SHA-256 309c8469258dda742793dce0ebea8e6dd393174f89934733ecc8b14c76f4ddd8

### depth.onnx

https://huggingface.co/onnx-community/depth-anything-v2-small/resolve/4472b7362082ad9968fee890ca0f1e5aca36b93d/onnx/model_quantized.onnx

27258801 bytes · SHA-256 fcf51f1b230362b28690bb9d1809bf0431f29cad20534e3f589bd7285547f20d

### lama_fp32.onnx

https://huggingface.co/Carve/LaMa-ONNX/resolve/c3c0c9e468934d62e79c329e35d82dd09ff8c444/lama_fp32.onnx

208044816 bytes · SHA-256 1faef5301d78db7dda502fe59966957ec4b79dd64e16f03ed96913c7a4eb68d6

### fill-q41.gguf

https://huggingface.co/gpustack/stable-diffusion-v1-5-inpainting-GGUF/resolve/21491e4f6af4723f2677172327ea34656da4ef3e/stable-diffusion-v1-5-inpainting-Q4_1.gguf

1763975392 bytes · SHA-256 c5aec4a8e5c720ab74132ec6553504290ffe84db6c5e51f87808600b10e25e35

### sd-400a530-win.zip

https://github.com/leejet/stable-diffusion.cpp/releases/download/master-1352-400a530/sd-master-400a530-bin-win-cpu-x64.zip

21088491 bytes · SHA-256 3e33a8c40f7527dcf2a9e0942f44df200529badc1ba7e747c3bc023dcd7e4be0

### sd-400a530-linux.zip

https://github.com/leejet/stable-diffusion.cpp/releases/download/master-1352-400a530/sd-master-400a530-bin-Linux-Ubuntu-24.04-x86_64.zip

35499266 bytes · SHA-256 d4ea6a1a1e3d98ae55efb136ea62c1e86406547896766fc14dd75cc75e9393dd
