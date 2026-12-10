# Modern Arşiv Şifre Kurtarma Arayüzü (Prototip 1)

Windows için Python 3.11+ ve `customtkinter` tabanlı, `.zip` ve `.rar` (RAR3/RAR5) arşivleri için modern şifre kurtarma arayüzü.

## Kurulum (Windows)

```bash
pip install -r requirements.txt
python main.py
```

## Klasör Yapısı

- `engines/` — Salt okunur motor bölgesi (`hashcat/`, `john/`, `prince/`). İlk açılışta eksik motorlar otomatik indirilir.
- `appdata/temp/` — Hashcat çalışma dizini (`cwd`) ve geçici `target.hash`.
- `appdata/data/` — Kırılan şifrelerin kalıcı arşivi (`cracked.potfile`).

   ## ⚠️ Yasal Uyarı / Disclaimer

**TR:** Bu yazılım yalnızca unutulan şifrelerin kurtarılması, siber güvenlik araştırmaları ve eğitim amaçlı geliştirilmiştir. Kullanıcıların bu aracı yalnızca kendi sahip oldukları veya açıkça izin aldıkları dosyalar üzerinde kullanmaları gerekmektedir. Yazılımın kötüye kullanımından veya yasa dışı faaliyetlerde kullanılmasından doğabilecek hiçbir hukuki sorumluluk geliştiriciye ait değildir. Tüm sorumluluk kullanıcıya aittir.

**EN:** This software is developed strictly for educational purposes, security research, and recovering forgotten passwords on archives you legally own or have explicit permission to access. The developer assumes no liability and is not responsible for any misuse or damage caused by this program. Use at your own risk.
