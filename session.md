# session.md — n8nOdoo Oturum Günlüğü

En yeni kayıt en üstte.

---

## 2026-10-25 — Çift md seti birleştirildi

**Yapılanlar:** Kullanıcı kararıyla küçük harfli set (`architect.md`, `backlog.md`, `session.md`, `task.md`, `CLAUDE.md`) tek kaynak oldu. Büyük harfli `ARCHITECTURE.md`, `BACKLOG.md`, `SESSION.md`, `TASKS.md` silindi; değerli içerikleri taşındı (yedek: `/root/yedekler/md-birlestirme-20261025/root/projects/odoo/n8nOdoo/`). `PROJECT_PLAN.md`, `ROADMAP.md`, `README.md` ve `docs/` kaldı. Taşınanlar: `architect.md`e intelligent.document alan listesi, zararlı dosya kontrolü, tam denetim kaydı ve ek harici aday listesi; `backlog.md`e ekleme şablonu; `task.md`ye M0–M9 görev listesi; bu günlüğe 2026-10-05 "Sonraki" kabul senaryoları (aşağıda). `CLAUDE.md`de dosya adı atıfları ve "çakışma bekliyor" notu güncellendi.

**Kararlar / neden:** Kullanıcı "çift md setlerini birleştir, küçük harfliler kalsın" dedi. Büyük harfli set eski (2026-10-06) ve yalnız kopyaydı; çakışma kayıtları artık geçersiz.

**Açık sorunlar:** Yok (bu konuda). `.gitignore` ve M1 Odoo testi hâlâ açık (`task.md`).

**Sıradaki adım:** `task.md` "Sıradaki" listesi (M1 Odoo testi).

## 2026-10-25

**Yapılanlar:** Md denetimi. `architect.md`, `backlog.md`, `session.md`, `task.md` küçük harfli dosyalar yoktu; büyük harfli `ARCHITECTURE.md`, `BACKLOG.md`, `SESSION.md`, `TASKS.md` kaynak alınarak oluşturuldu. `CLAUDE.md` güncel kaldı, yalnız oturum/görev dosya adları düzeltilip küçük harfli karşılıkları eklendi. Kod değiştirilmedi. Gizli bilgi taraması (n8n, schemas, docs) temiz.

**Kararlar / neden:** Yeni küçük harfli dosyalar kural gereği oluşturuldu; büyük harfli dosyalar silinmedi (hangisinin kaynak olacağı kullanıcı kararı). (eski kayıt: bu karar aynı gün verildi, üstteki 2026-10-25 kaydına bakın.)

**Açık sorunlar:** Büyük ve küçük harfli dosya çiftleri aynı içeriği iki kez tutuyor; güncelleme kaymasına açık.

**Sıradaki adım:** `task.md` içindeki çakışma maddesi için kullanıcı kararı.

## 2026-10-06

- Tüm .md belgeleri Türkçeye çevrildi; "belgeler İngilizce" kuralı "belgeler Türkçe" olarak değiştirildi.

## 2026-10-05

- Şablondan üretilmiş `CLAUDE.md`, `BACKLOG.md` ve `SESSION.md`, depodan (README, ARCHITECTURE, PROJECT_PLAN, ROADMAP, docs/, şema, iş akışı) türetilen içerikle değiştirildi.
- Açık: `.gitignore` yok; test yok; M1 iş ortağı arama iş akışı gerçek Odoo 18 örneğine karşı çalıştırılmadı.
- Sonraki (eski `SESSION.md` kaydından): `001_odoo_partner_lookup.json`'u salt okunur API kullanıcısıyla Odoo test DB'sine karşı çalıştır ve `docs/M1-ODOO-PARTNER-MATCHING-API.md` kabul senaryolarının sonuçlarını kaydet (bilinen VKN, yalnızca müşteri, yalnızca tedarikçi, her ikisi, belirsiz, VKN eksik, pasif, çoklu şirket, kimlik doğrulama hatası, zaman aşımı).

## 2026-09-29

- İş ortağı eşleştirme ve belge yönlendirme kuralları (`docs/M0-PARTNER-MATCHING.md`).
- Odoo iş ortağı eşleştirme API tasarımı (`docs/M1-ODOO-PARTNER-MATCHING-API.md`).
- İlk n8n iş akışı: VKN ile salt okunur Odoo iş ortağı araması.

## 2026-09-28

- Proje belgeleri oluşturuldu (README, ARCHITECTURE, PROJECT_PLAN, ROADMAP, TASKS).
- M0 yeniden kullanım değerlendirmesi ve fatura-LLM referans analizi.
- Normalleştirilmiş tedarikçi faturası JSON şeması.
