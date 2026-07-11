# OMEGON AUTOCODER — FINAL SOURCE

Pełne źródła projektu są przechowywane w `source-parts/` jako podzielone archiwum Base64. GitHub Actions rekonstruuje je automatycznie, weryfikuje SHA-256 i buduje:

- `OMEGON.exe`
- `OMEGON_Setup.exe`
- `OMEGON_RELEASE.zip`
- `OMEGON_SOURCE.zip`

Lokalna rekonstrukcja:

```powershell
Set-ExecutionPolicy -Scope Process Bypass
.\RECONSTRUCT_OMEGON.ps1
cd .\source
.\BUILD_OMEGON.ps1
```

SHA-256 archiwum źródłowego:

```text
25cd382821eba725f005f05b35d8f05f301b3d0b1a1a71344dc309a38ea82d72
```

Projekt: lokalny standalone agent programistyczny dla Windows 11 x64, WPF .NET 8 + Rust tonic/tokio + gRPC + WiX 4, HUD 500×500, lokalny Ollama bez wymaganego klucza API.
