# architect.md — n8nOdoo Mimarisi

> Tek mimari kaynağı bu dosyadır (2026-10-25'te büyük harfli `ARCHITECTURE.md` ile birleştirildi ve silindi; ayrıntı `session.md`).

## Sistem akışı

```
E-posta / WhatsApp / Web / API
   └─► n8n (kanal, orkestrasyon, yeniden deneme, yönlendirme)
        └─► Belge alımı → OCR / görüntü → AI sınıflandırma → yapılandırılmış JSON
             └─► Odoo arama (iş ortağı + satın alma siparişi)
                  └─► Deterministik kurallar
                       ├─► otomatik işlem
                       └─► onay (insan)
                  └─► Odoo (taslak kayıt) → DMS (orijinal belge) + denetim kaydı
```

## Sorumluluk sınırları

| Bileşen | Sorumluluk |
|---|---|
| n8n | Kanal entegrasyonu, iş akışı orkestrasyonu, yeniden deneme / zaman aşımı, yönlendirme, OCR/AI ve Odoo çağrıları, onay bildirimleri |
| Odoo | Ana/iş verileri (iş ortağı, ürün, sipariş, muhasebe), yetkili doğrulama verisi, nihai iş kaydı, onay durumu |
| AI | Sınıflandırma, OCR yorumu, veri çıkarma, eşleştirme önerisi. Muhasebe gerçekleri için nihai otorite değildir |
| Kurallar | Deterministik ve bağımsız test edilebilir (tedarikçi var mı, fatura no var mı, mükerrer mi, PO var mı, toplam toleransı, şirket/para birimi/vergi) |
| DMS | Orijinal belge ve meta veriler. Birincil aday: OCA DMS |
| Denetim | Kanal, kaynak mesaj kimliği, workflow ve n8n çalıştırma kimliği, zamanlar, çıkarılan veri, doğrulama ve onay kararları, Odoo kayıt kimlikleri, hatalar |

## Idempotency

Tedarikçi faturası mükerrer anahtarı: `company + document_type + supplier_tax_id + invoice_number + invoice_date`. Mümkünse belge hash'i ve kaynak mesaj kimliği de saklanır.

## Önerilen Odoo modülü

`intelligent_document` — ana model `intelligent.document`. Durum makinesi:

`received → processing → classified → extracted → validated → approval_required → approved → completed`

Son/hata durumları: `rejected`, `failed`, `manual_review`, `cancelled`.

Önerilen alanlar: `name`, `source_channel`, `source_message_id`, `document_type`, `document_subtype`, `partner_id`, `company_id`, `attachment_id`, `ai_confidence`, `validation_status`, `approval_status`, `odoo_model`, `odoo_record_id`, `workflow_execution_id`, `risk_level`, `error_message`, `created_at`, `processed_at`.

## Mevcut durum (2026-10-25)

- Odoo modülü yok. Tek çalışan parça: `n8n/workflows/001_odoo_partner_lookup.json` (salt okunur VKN araması, `res.partner.search_read`).
- Bu sunucuda çalışan n8n örneği yok (CLAUDE.md).
- Şema: `schemas/invoice.schema.json`.

## Güvenlik

En az yetkili Odoo API kullanıcısı; kimlik bilgileri yalnız n8n ortam değişkenleri (`ODOO_BASE_URL`, `ODOO_DB`, `ODOO_UID`, `ODOO_API_KEY`). Güvenli webhook, yükleme doğrulama, zararlı dosya kontrolü, prompt-injection savunması, KVKK kontrolü, yüksek riskli işlemlerde onay, tedarikçi banka hesabında otomatik değişiklik yok, tam denetim kaydı.

## Harici proje yeniden kullanımı

Adaylar: OCA DMS (büyük olasılıkla kullanılacak), Apexive odoo-llm, fatura AI içe aktarma modülleri, güncel n8n/Odoo entegrasyon seçenekleri, Odoo↔n8n köprü projeleri, WhatsApp↔n8n↔Odoo örnekleri. Özel n8n node'u yazmadan önce bunlar değerlendirilir. Odoo 18 uyumu, lisans, bakım ve güvenlik kontrol edilmeden bağımlılık eklenmez (ayrıntı `docs/M0-REUSE-MATRIX.md`).
