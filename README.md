<p align="center">
  <img src="yey.svg" alt="Yey terminali animasyonu" width="800">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/s%C3%BCr%C3%BCm-0.5-ff4f8b?style=for-the-badge" alt="sürüm 0.5">
  <img src="https://img.shields.io/badge/Assembly-x86-ff9f1c?style=for-the-badge" alt="x86 Assembly">
  <img src="https://img.shields.io/badge/Linux-yok-06d6a0?style=for-the-badge" alt="Linux yok">
  <img src="https://img.shields.io/badge/k%C3%BCt%C3%BCphane-GahLib-c77dff?style=for-the-badge" alt="GahLib">
</p>

# 🌈 Yey

**Yey**, **GahOS**'un terminali. GahOS, Linux olmadan x86 Assembly ile sıfırdan yazılan mini bir işletim sistemidir; ekran, klavye ve disk için BIOS'u kullanır.

## ⚡ Komutlar

| Komut | Ne yapar |
|---|---|
| `yardim` | komut listesi |
| `temizle` | ekranı temizler |
| `logo` | açılış ekranını gösterir |
| `saat` | saati gösterir |
| `tarih` | tarihi gösterir |
| `yaz merhaba` | yazdığını tekrarlar |
| `hesap 12+5` | toplama, çıkarma, çarpma, bölme (`+ - * x /`) |
| `zar` | zar atar |
| `bellek` | RAM miktarı |
| `renk` | renk temasını değiştirir |
| `hakkinda` | GahOS bilgisi |
| `yeniden` | yeniden başlatır |
| `kapat` | bilgisayarı kapatır |

## 📚 GahLib

| Fonksiyon | İşi |
|---|---|
| `print`, `putc`, `newline` | ekrana yazar |
| `readline` | klavyeden satır okur |
| `cls`, `textmode` | ekranı temizler, yazı moduna geçer |
| `skip`, `number` | boşluk atlar, sayı okur |
| `printnum`, `bcd` | sayı, saat ve tarih yazar |

## 🚀 Derle ve çalıştır

Gerekenler: `nasm`, `qemu-system-x86_64`, `python3` ve `Pillow`.

```bash
sh build.sh
qemu-system-x86_64 -rtc base=localtime -drive format=raw,file=gahos.img
```

## 📁 Dosyalar

| Dosya | İçerik |
|---|---|
| `boot.asm` | açılış sektörü |
| `kernel.asm` | açılış ekranı, Yey ve komutlar |
| `gahlib.asm` | ortak kütüphane |
| `logo.png` | GahOS logosu |
| `logo.py` | logoyu açılış görseline çevirir |
| `build.sh` | disk imajını üretir |
