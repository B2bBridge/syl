# SYL — Soylu Yazilim Lisani

> Bilingual scripting language — Turkish and English keywords in one

[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.11%2B-blue.svg)](https://python.org)
[![SYL](https://img.shields.io/badge/language-SYL-cyan.svg)](https://github.com/mustafa-soylu-full-stack-developer/syl)
[![Live](https://img.shields.io/badge/live-GitHub%20Pages-green.svg)](https://mustafa-soylu-full-stack-developer.github.io/syl/)

**[Canli Site / Live Site](https://mustafa-soylu-full-stack-developer.github.io/syl/)** — [GitHub](https://github.com/mustafa-soylu-full-stack-developer/syl) — [Issues](https://github.com/mustafa-soylu-full-stack-developer/syl/issues)

---

## Turkce

SYL (Soylu Yazilim Lisani), 2008 yilinda gelistirilmeye baslanan, Turkce ve Ingilizce anahtar kelimeleri ayni anda destekleyen acik kaynak betik dilidir. Orhun alfabesinden ilham alinmis, sifir harici bagimlilikla calisir.

### Ozellikler

- Iki dilli cekirdek: TANIMLA/LET, YAZDIR/PRINT, EGER/IF
- Sifir harici bagimlilik (Python standart kutuphanesi)
- SylAmbar: JSON belge veritabani dahil
- SylSir v2: RSA-4096 + AES-256-GCM sifreleme dahil
- SylDamga v2: QR kod, steganografi, Orhun transliterasyon
- Python 3.11-3.14 CI gecti

### Kurulum

```bash
git clone https://github.com/mustafa-soylu-full-stack-developer/syl.git
cd syl
pip install -r requirements.txt
python syl_motor.py ornekler/merhaba.syl
python -m unittest discover -s tests -v
```

---

## English

SYL (Soylu Yazilim Lisani) is an open-source scripting language developed since 2008 that accepts Turkish and English keywords interchangeably. Inspired by the Orkhon script, zero external dependencies.

### Features

- Bilingual core: TANIMLA/LET, YAZDIR/PRINT, EGER/IF
- Zero external dependencies
- SylAmbar: JSON document database included
- SylSir v2: RSA-4096 + AES-256-GCM encryption included
- SylDamga v2: QR code, steganography, Orkhon transliteration
- CI passing on Python 3.11-3.14

---

## SYL Ekosistemi

Bu proje SYL programlama dili ekosistemi ile geliştirilmiştir.

| Modül | Aciklama |
|-------|----------|
| [SYL](https://github.com/mustafa-soylu-full-stack-developer/syl) | Iki dilli programlama dili (TR/EN) |
| [SylSir v2](https://github.com/mustafa-soylu-full-stack-developer/sylsir) | RSA-4096 + AES-256-GCM sifreleme |
| [SylDamga v2](https://github.com/mustafa-soylu-full-stack-developer/syldamga) | QR kod, steganografi, Orhun |
| [SylAmbar](https://github.com/mustafa-soylu-full-stack-developer/sylambar) | JSON belge veritabani |
| [SylOz](https://github.com/mustafa-soylu-full-stack-developer/syloz) | SHA-256/512/BLAKE2b ozet motoru |
| [SylGor](https://github.com/mustafa-soylu-full-stack-developer/sylgor) | .syl → HTML5 donusturucu |

---

## PWA — Cihazina Yukle / Install on Device

| Platform | Steps |
|----------|-------|
| Android | Chrome → menu → Add to Home Screen |
| iPhone/iPad | Safari → Share → Add to Home Screen |
| Windows/Mac | Chrome/Edge → address bar icon → Install |

Internetsiz calisir · Reklam yok · Veri toplanmaz · MIT lisansi

---

## Katki / Contributing

- [Oneri Gonder / Suggest an improvement](https://github.com/mustafa-soylu-full-stack-developer/syl/issues/new?template=suggestion.md)
- [Hata Bildir / Report a bug](https://github.com/mustafa-soylu-full-stack-developer/syl/issues/new?template=bug_report.md)
- Pull Request: `main` branch'ine gonderin, CI gecmeli

---

## Iletisim / Contact

[![GitHub](https://img.shields.io/badge/GitHub-mustafa-soylu-full-stack-developer-black.svg?logo=github)](https://github.com/mustafa-soylu-full-stack-developer)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Mustafa%20SOYLU-0077B5.svg?logo=linkedin)](https://www.linkedin.com/in/mustafa-soylu-full-stack-developer/)
[![X](https://img.shields.io/badge/X-mustafasoylu-black.svg?logo=x)](https://x.com/mustafasoylu)

---

<sub>Mustafa SOYLU tarafindan insanlik adina ucretsiz gelistirilmistir. / Developed free of charge by Mustafa SOYLU for the benefit of everyone.</sub>


---

## SYL Motor Mimarisi

> Tam mimari dökümü: https://mustafa-soylu-full-stack-developer.github.io/syl/cekirdek.html

### Pipeline

```
Kaynak Kod (.syl)
    ↓ Lexer (Tokenizer)
    ↓   TANIMLA → LET · YAZDIR → PRINT (Türkçe/İngilizce eşleştirme)
    ↓ Parser
    ↓   Token listesi → AST (Abstract Syntax Tree) ağacı
    ↓ Evaluator (Interpreter)
    ↓   AST → çalıştırma → çıktı
    ↓ Çıktı
        stdout / HTTP (SylWebSunucusu) / SylAmbar veritabanı
```

### Güvenlik Sabitleri

```python
MAX_SOURCE_BYTES  = 64 * 1024    # Kaynak: maks 64 KB
MAX_OUTPUT_BYTES  = 64 * 1024    # Çıktı: maks 64 KB
MAX_LOOP_ITEMS    = 10_000       # Döngü: maks 10.000 iterasyon
MAX_CALL_DEPTH    = 100          # Özyineleme: maks 100 derinlik
MAX_FILE_BYTES    = 2 * 1024 * 1024  # Dosya: maks 2 MB
```

### .bezeme CSS Sistemi

```
yazi-rengi → color · yazi-boyutu → font-size · arkaplan → background
kose-yuvarla → border-radius · golge → box-shadow · canlandir → animation
```

### Sahada Kullanım — SYL CMS

SYL çekirdeği teoride kalmıyor. [SYL CMS](https://mustafa-soylu-full-stack-developer.github.io/syl-cms/),
motorun gerçek sahada kullanım örneğidir:
- **SylAmbar** → veri depolama
- **SylSir v2** → AES-256-GCM oturum şifreleme
- **SylOz** → SHA-256 bütünlük kontrolü
- **SylGor** → .syl → HTML5 render

Demo: https://mustafa-soylu-full-stack-developer.github.io/syl-cms/ — Giriş: `admin` / `syl2024`
