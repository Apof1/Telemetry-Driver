<p align="right"><a href="README.md"><img src="docs/dil/tr-on.svg" height="34" alt="Türkçe"></a> <a href="README.en.md"><img src="docs/dil/en-off.svg" height="34" alt="English"></a></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/kapak-dark.svg">
  <img src="docs/kapak-light.svg" alt="Telemetry Driver" width="100%">
</picture>

Pixhawk telemetri modülünü Windows bilgisayara takınca COM portu görünmüyorsa gereken sürücü. Silicon Labs'in CP210x USB-seri sürücüsünün 11.3.0 sürümüdür; aramakla uğraşmamak için buraya koydum.

```mermaid
flowchart LR
    P[Pixhawk] --- T1[Telemetri modülü] -. radyo .- T2[Telemetri modülü] -- USB --> S[Bu sürücü] --> C[COM portu] --> M[Mission Planner / QGroundControl]
```

## Kurulum

1. Depoyu indir (**Code > Download ZIP**) ve klasöre çıkar.
2. `silabser.inf` dosyasına sağ tıkla, **Yükle**'yi seç.
3. Telemetri modülünü tak. Aygıt Yöneticisi'nde **Bağlantı Noktaları** altında yeni bir COM portu görünür.
4. Yer istasyonu yazılımında o portu seç.

Windows 10 (1803 ve sonrası) ile Windows 11'de çalışır. Desteklenen çipler: CP2102, CP2102N, CP2103, CP2104, CP2105, CP2108, CP2109.

## Dosyalar

| Dosya | Ne |
|---|---|
| `silabser.inf`, `silabser.cat` | Sürücü tanımı ve imzası |
| `x64`, `x86`, `arm`, `arm64` | İşlemciye göre sürücü dosyaları |
| `UpdateParam.bat`, `UpdateParameters.reg` | Silicon Labs'in isteğe bağlı kayıt ayarları |
| [`RELEASE_NOTES.txt`](RELEASE_NOTES.txt) | Silicon Labs'in sürüm notları |

Sürücü Silicon Labs'e aittir, lisansı [LICENSE](LICENSE) dosyasındadır. Bu depoda sürücüye bir değişiklik yapılmadı.
