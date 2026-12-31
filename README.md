# LarpCity (`v1.3.1`) — Direct3D 12 Heap & `F10`/`F9` Telemetry Suite

**larp** (`v1.3.1`, GPL-3.0) pairs **LarpCity** CNF compatibility configurations with a zero-dependency **Python** `F10` upscaler profile generator and `F9` VRAM descriptor-heap calculator supporting NVIDIA RTX, AMD Radeon, and Linux Proton shader caches.
<img width="617" height="324" alt="images1" src="https://github.com/user-attachments/assets/b2b8447f-34b0-4b61-b04b-c67e4392d524" />

<img width="1280" height="718" alt="images2" src="https://github.com/user-attachments/assets/86acdb97-1204-4b11-8e03-82e877ef5491" />
<img width="1280" height="717" alt="images3" src="https://github.com/user-attachments/assets/af2426af-b21b-4c79-a6f2-460c21121c3c" />

## Descriptor Heap & `F10`/`F9` Telemetry Controls

- **VRAM Pool Guardrails**: Computes safe texture streaming budgets and D3D12 descriptor-heap headroom for 8 GB, 12 GB, 16 GB, and 24 GB GPUs.
- **`F10` Upscaler Profiles**: Emits balanced DLSS / FSR quality targets and frame-pacing limits tailored to high-refresh displays.
- **Proton & Shader Cache Paths**: Validates clean shader-cache directories for dual-boot and Linux Proton runners without modifying core binaries.

<img width="1280" height="721" alt="images4" src="https://github.com/user-attachments/assets/a5818409-e1c9-4d06-82ab-ca75d4c35483" />

## Python Telemetry CLI Usage

```bash
python -B -m larp_telemetry.cli profile --gpu rtx --vram-gb 16 --upscaler dlss
```
<img width="1280" height="727" alt="images6" src="https://github.com/user-attachments/assets/040f6da2-eb64-4fdb-9106-bce840e00247" />
