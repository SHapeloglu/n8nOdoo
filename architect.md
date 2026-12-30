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


---

## Eski ARCHITECTURE.md (tam içerik, geri taşındı)

# Mimari

## Sistem akışı

```
Email / WhatsApp / Web / API
            |
            v
           n8n
            |
            v
      Document Intake
            |
            v
        OCR / Vision
            |
            v
       AI Classification
            |
            v
      Structured JSON
            |
            v
       Odoo Lookup
            |
      +-----+-----+
      |           |
   Partner      PO/Order
      |           |
      +-----+-----+
            |
            v
     Deterministic Rules
            |
      +-----+-----+
      |           |
   Automatic    Approval
      |           |
      +-----+-----+
            |
            v
          Odoo
        /       \
       v         v
      DMS      Audit
```

(E-posta / WhatsApp / Web / API → n8n → belge alımı → OCR / görüntü → AI sınıflandırma → yapılandırılmış JSON → Odoo araması (iş ortağı + satın alma siparişi) → deterministik kurallar → otomatik veya onaylı → Odoo → DMS ve denetim kaydı)

## Sorumluluk sınırları

### n8n

- Kanal entegrasyonu
- İş akışı orkestrasyonu
- Yeniden deneme/zaman aşımı yönetimi
- Yönlendirme
- OCR/AI servislerini çağırma
- Odoo'yu çağırma
- Onay bildirimleri

### Odoo

- Ana/iş verileri
- İş ortakları, ürünler, siparişler ve muhasebe kayıtları
- Yetkili doğrulama verisi
- Nihai iş kayıtları
- Uygun olduğunda onay durumu

### AI

- Sınıflandırma
- OCR/görüntü yorumlama
- Yapılandırılmış veri çıkarma
- Varlık eşleştirme önerileri
- Muhasebe/iş gerçekleri için asla nihai otorite değildir

### Kurallar

Kurallar deterministik ve bağımsız olarak test edilebilir olmalıdır.

Örnekler:

- tedarikçi mevcut
- fatura numarası var
- fatura mükerrer değil
- satın alma siparişi mevcut
- sipariş ve fatura toplamları yapılandırılan tolerans içinde
- şirket/para birimi/vergi koşulları geçerli
- tedarikçi banka hesabı değişiklikleri her zaman insan doğrulaması gerektirir

### DMS

Orijinal belge ve ilgili meta veriler arşivlenir. Yeniden kullanım için birincil aday OCA DMS'tir.

### Denetim

Kaydedilecekler:

- kaynak kanal
- kaynak mesaj/belge kimliği
- iş akışı kimliği
- n8n çalıştırma kimliği
- zaman damgaları
- çıkarılan veri
- doğrulama sonuçları
- onay kararları
- Odoo kayıt kimlikleri
- hatalar ve yeniden denemeler

## Idempotency

Tedarikçi faturaları aşağıdaki gibi deterministik bir mükerrer anahtarı kullanmalı:

`company + document_type + supplier_tax_id + invoice_number + invoice_date`

Mümkün olduğunda belge hash'leri ve kaynak mesaj kimlikleri de saklanmalı.

## Güvenlik

- En az yetkili kimlik bilgileri
- Güvenli webhook'lar
- Yükleme doğrulaması
- Zararlı dosya kontrolleri
- Prompt-injection savunması
- Kişisel veri/KVKK kontrolleri
- Yüksek riskli işlemler için onay kontrolleri
- Tedarikçi banka hesabında otomatik değişiklik yok
- Tam denetim kaydı

## Önerilen Odoo modülü

`intelligent_document`

Ana model: `intelligent.document`

Önerilen alanlar:

- name
- source_channel
- source_message_id
- document_type
- document_subtype
- partner_id
- company_id
- attachment_id
- ai_confidence
- validation_status
- approval_status
- odoo_model
- odoo_record_id
- workflow_execution_id
- risk_level
- error_message
- created_at
- processed_at

Durum makinesi:

`received → processing → classified → extracted → validated → approval_required → approved → completed`

Alternatif son/hata durumları:

`rejected`, `failed`, `manual_review`, `cancelled`

## Harici proje yeniden kullanımı

İncelenecek ilk adaylar:

- OCA DMS — büyük olasılıkla yeniden kullanılacak
- Apexive odoo-llm — seçici yeniden kullanım/referans olarak değerlendir
- fatura AI içe aktarma modülleri — değerlendir
- güncel n8n/Odoo entegrasyon seçenekleri — özel node yazmadan önce değerlendir
- Odoo↔n8n köprü projeleri — değerlendir
- WhatsApp↔n8n↔Odoo örnekleri — değerlendir

Odoo 18 uyumluluğu, lisans, güvenlik, bakım durumu ve mimari uyum kontrol edilmeden hiçbir harici bağımlılık benimsenmemeli.
