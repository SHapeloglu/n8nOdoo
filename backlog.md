# backlog.md — n8nOdoo Fikir Havuzu

> Tek fikir havuzu bu dosyadır (2026-10-25'te büyük harfli `BACKLOG.md` ile birleştirildi ve silindi). Planlı kapsam `ROADMAP.md` ve `task.md` içinde.

- **Girdi kanalı olarak UBL-TR e-Fatura XML:** tedarikçi e-Fatura gönderdiğinde OCR yerine yapılandırılmış XML doğrudan ayrıştırılsın (`l10n_tr_sovos_efatura` bilgisi yeniden kullanılsın). Sovos tarafına dokunulmaz.
- **Yerel OCR + LLM seçeneği** (veri gizliliği): `trocr-faz1` deneyimi, Ollama ile yerel LLM. Not: OCR tarafı ayrı projedir, bu repo yalnız entegrasyon yapar.
- **Güven skoruna göre yönlendirme:** yalnız eşik üstü otomatik işlenir, gerisi onay kuyruğuna gider.
- **v0.4 için mevcut WhatsApp modüllerini yeniden kullan:** `mail_gateway_whatsapp`, `wa_erp_bot` (`wa_erp_bot` 2026-10-25 itibarıyla dondurulmuş; devam kararı 2026-11-18).
- **Metrik paneli:** kanal başına belge sayısı, otomatik / onaylı oranı, veri çıkarma hata oranı.

## Ekleme Şablonu

```markdown
### Başlık
- **Kategori:** yeni özellik / iyileştirme / teknik borç
- **Neden:** kısa gerekçe
- **Notlar:** etkilenen modeller / dosyalar
```
