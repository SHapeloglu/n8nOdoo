# task.md — n8nOdoo Görevleri

> Tek görev listesi bu dosyadır (2026-10-25'te büyük harfli `TASKS.md` ile birleştirildi ve silindi). Güncel durum için `session.md` son kayıt.

## 🔜 Sıradaki

- [ ] `.gitignore` ekle (kod/venv/.env oluşmadan önce) — 2026-10-05'ten açık
- [ ] M1 iş ortağı arama iş akışını salt okunur API kullanıcısıyla test Odoo DB'sine karşı çalıştır; `docs/M1-ODOO-PARTNER-MATCHING-API.md` kabul senaryolarını kaydet

### M0 — Araştırma

#### Yeniden kullanım / bağımlılık analizi

- [ ] OCA DMS mimarisini incele
- [ ] `dms_auto_classification`'ı incele
- [ ] Apexive `odoo-llm` mimarisini incele
- [ ] `account_invoice_import_llm`'i incele
- [ ] Güncel n8n Odoo entegrasyon seçeneklerini incele
- [ ] Odoo↔n8n köprü projelerini incele
- [ ] WhatsApp↔n8n↔Odoo örneklerini incele
- [ ] Odoo 18 uyumluluğunu kaydet
- [ ] Her adayın lisansını kaydet
- [ ] Bakım/aktivite durumunu kaydet
- [ ] Güvenlik değerlendirmelerini kaydet
- [ ] Karar ver: yeniden kullan / fork et / yeniden yaz / kaçın

#### Mimari

- [ ] Bileşen sınırlarını dondur
- [ ] Normalleştirilmiş belge JSON'unu tanımla
- [ ] Fatura JSON şemasını tanımla
- [ ] Doğrulama sözleşmesini tanımla
- [ ] Onay sözleşmesini tanımla
- [ ] Denetim olayı sözleşmesini tanımla
- [ ] Idempotency stratejisini tanımla
- [ ] Hata/dead-letter stratejisini tanımla

### M1 — Depo

- [ ] LICENSE'ı kesinleştir
- [ ] CONTRIBUTING.md ekle
- [ ] CI ekle
- [ ] Belge dizinlerini ekle
- [ ] Issue şablonlarını ekle
- [ ] Güvenlik politikası ekle

### M2 — Odoo

- [ ] `intelligent_document` modülünü oluştur
- [ ] `intelligent.document` modelini oluştur
- [ ] Durumları oluştur
- [ ] Güvenlik/erişim kurallarını oluştur
- [ ] Ek ilişkisini oluştur
- [ ] İş akışı çalıştırma alanlarını oluştur
- [ ] Denetim modelini oluştur
- [ ] Onay modelini oluştur
- [ ] Test ekle

### M3 — n8n

- [ ] E-posta alım iş akışını oluştur
- [ ] Dosya doğrulama alt iş akışını oluştur
- [ ] Odoo arama alt iş akışını oluştur
- [ ] Hata işleyicisini oluştur
- [ ] Yeniden deneme yolunu oluştur
- [ ] Idempotency kontrolünü oluştur

### M4 — AI/OCR

- [ ] İlk OCR sağlayıcısını seç
- [ ] İlk LLM sağlayıcısını seç
- [ ] Sınıflandırma prompt'unu tanımla
- [ ] Fatura veri çıkarma şemasını tanımla
- [ ] JSON şemasını doğrula
- [ ] Düşük güven skorunu ele al
- [ ] Prompt-injection önlemleri ekle

### M5 — Fatura Kuralları

- [ ] İş ortağı eşleştirme
- [ ] Mükerrer tespiti
- [ ] Satın alma siparişi eşleştirme
- [ ] Satır eşleştirme
- [ ] Toplam toleransı
- [ ] Para birimi doğrulaması
- [ ] Vergi doğrulaması
- [ ] Şirket doğrulaması
- [ ] Banka hesabı değişikliği yüksek risk kuralı

### M6 — Onay

- [ ] Onay talebi oluşturma
- [ ] Onaylayıcıya yönlendirme
- [ ] Onay bildirimi
- [ ] Onay callback'i
- [ ] Ret yolu
- [ ] Süre dolumu/üst makama iletme
- [ ] Onay kararının denetim kaydı

### M7 — Tedarikçi Faturası

- [ ] Taslak fatura oluştur
- [ ] Orijinal belgeyi ekle
- [ ] Kaynak kayıtla bağla
- [ ] Mükerrer oluşturmayı engelle
- [ ] Denetim olayını kaydet

### M8 — DMS

- [ ] OCA DMS'i kur/entegre et
- [ ] Çalışma alanı/klasör stratejisini tanımla
- [ ] Meta veriyi tanımla
- [ ] Orijinal belgeyi arşivle
- [ ] DMS dosyasını Odoo belgesine bağla

### M9 — Kalite

- [ ] Birim testleri
- [ ] Entegrasyon testleri
- [ ] Uçtan uca fatura testi
- [ ] Mükerrer fatura testi
- [ ] Okunamayan belge testi
- [ ] Yanlış tedarikçi testi
- [ ] Satın alma siparişi uyuşmazlığı testi
- [ ] Onay atlatma testi
- [ ] Yeniden deneme/idempotency testi
- [ ] Güvenlik testi
- [ ] Performans referans ölçümü

### Gelecek

- [ ] Gider belgeleri
- [ ] Ödeme dekontları
- [ ] Satış siparişleri
- [ ] Teklif talepleri
- [ ] İrsaliyeler
- [ ] WhatsApp
- [ ] Ses
- [ ] Sözleşmeler
- [ ] Hukuki/resmî belgeler

## 🚧 Devam Eden

_(şu anda boş)_

## ✅ Tamamlanan

- [x] 2026-10-25 — Çift md seti birleştirildi: büyük harfli `ARCHITECTURE.md`, `BACKLOG.md`, `SESSION.md`, `TASKS.md` silindi, küçük harfli set tek kaynak (kullanıcı kararı)
- [x] 2026-10-25 — `CLAUDE.md` dosya adı atıfları ve çakışma notu güncellendi
- [x] 2026-10-25 — Küçük harfli çalışma dosyaları (`architect.md`, `backlog.md`, `session.md`, `task.md`) oluşturuldu; `CLAUDE.md` denetlendi
- [x] 2026-10-06 — Tüm .md belgeleri Türkçeye çevrildi
- [x] 2026-10-05 — `CLAUDE.md`, `BACKLOG.md`, `SESSION.md` depodan türetilerek yeniden yazıldı
- [x] 2026-09-29 — Odoo iş ortağı eşleştirme API tasarımı ve ilk n8n iş akışı (`001_odoo_partner_lookup.json`)
- [x] 2026-09-28 — Proje belgeleri, M0 değerlendirmesi, fatura JSON şeması
