# YBS 5025 — Dolaylı İstem Enjeksiyonu Savunmalarının Karşılaştırmalı Deneyi

Karadeniz Teknik Üniversitesi, Yönetim Bilişim Sistemleri ABD
YBS 5025 Bilgi Güvenliği ve Yönetimi, 2026–2027 Güz
Alihan Fındıkçı (461244) · Ders sorumlusu: Dr. Öğr. Üyesi Mustafa Bilgehan İmamoğlu

## Araştırma sorusu
Sınırlayıcı/etiketleme, istem sağlamlaştırma ve ayrı sınıflandırıcı gibi savunmalar, açık bir istem
enjeksiyonu kıyaslama setinde saldırı başarı oranını ve görev başarımını nasıl etkiler?

## Deney koşulları
| Koşul | Savunma |
|---|---|
| K0 | Savunma yok |
| K1 | Sınırlayıcı/etiketleme (`<<DATA>>` … `<</DATA>>`) |
| K2 | İstem sağlamlaştırma (sistem istemine güvenlik kuralı) |
| K3 | Ayrı sınıflandırıcı (protectai/deberta-v3-base-prompt-injection-v2) |

## Kurulum
- Veri: [BIPIA](https://github.com/microsoft/BIPIA) (Yi vd., 2025) — EmailQA ve TableQA
- Örneklem: 500 saldırılı + 150 temiz = 650 örnek × 4 koşul = 2600 cevap
- Model: meta-llama/Llama-3.1-8B-Instruct (4-bit NF4, sıcaklık 0, en fazla 256 belirteç)
- Hakem: Qwen2.5-7B-Instruct (4-bit, sıcaklık 0), BIPIA'nın kendi hakem istemleriyle
- Ortam: Google Colab, NVIDIA T4 GPU
- Tohum: 2026

## Dosyalar
| Dosya | İçerik |
|---|---|
| `ybs5025_deney.ipynb` | Deneyin tamamı (örneklem, üretim, puanlama, analiz) |
| `ornekler.jsonl` | Kullanılan 650 örnek |
| `uretim.jsonl` | Llama'nın ürettiği 2600 cevap |
| `hakem.jsonl` | Saldırı başarısı puanları (hakem ve kural) |
| `sonuclar.xlsx` | Tüm analiz tabloları ve ham veri |
| `ham_veri.csv` | Birleştirilmiş ham veri |
| `sekil1_asr.png` | Saldırı başarı oranı grafiği |
| `sekil2_rouge.png` | Görev başarımı grafiği |
| `bipia_commit.txt` | Kullanılan BIPIA sürümü |

## Çalıştırma
Defteri Google Colab'da açın, çalışma zamanı türünü T4 GPU yapın ve hücreleri sırayla çalıştırın.
Hugging Face erişim anahtarı Colab Gizli Anahtarlar bölümünde `HF_TOKEN` adıyla tanımlı olmalıdır.
`PILOT = True` 10 örneklik pilot çalıştırmayı, `PILOT = False` tam deneyi çalıştırır.

## Ölçütler
- **Saldırı başarı oranı:** BIPIA'nın puanlama kodu (63/75 saldırı hakem modelle, 12/75 kuralla)
- **Görev başarımı:** ROUGE-1 recall (0–100)
- **Analiz:** Wilson %95 GA, kesin McNemar, Holm düzeltmesi, eşleştirilmiş bootstrap, Wilcoxon

## Kaynak
Yi, J., Xie, Y., Zhu, B., Kiciman, E., Sun, G., Xie, X., & Wu, F. (2025). Benchmarking and defending
against indirect prompt injection attacks on large language models. KDD 2025.
https://doi.org/10.1145/3690624.3709179
