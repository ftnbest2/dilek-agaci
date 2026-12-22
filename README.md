# Dilek Ağacı — dilekagaci.xyz

Tek sayfalık site: Supabase'den dilekleri okur/yazar, Vercel'e statik olarak yayınlanır.

## Kurulum
1. Supabase projesi: `dilek-agaci` — `wishes` tablosu (SQL, taşıma planında).
2. `config.js` içine Supabase Project URL + anon key yaz (anon key herkese açık kullanıma uygundur; yazma kuralları RLS politikalarıyla korunur).
3. Vercel: Bu klasörü içeren repoyu import et (framework: Other / static), yayınla.
4. Vercel > Domains: `dilekagaci.xyz` ekle; Vercel'in verdiği DNS kayıtlarını Hostinger panelinde domainin DNS bölümüne gir.
5. ICANN e-posta doğrulaması: tamamlandı (23 Ara 2026).

## Dosyalar
- `index.html` — sayfa, kar efekti, geri sayım, ağaç, dilek formu, liste
- `config.js` — Supabase bağlantı bilgileri (URL + anon key buraya)
- `vercel.json` — statik yayın ayarı
