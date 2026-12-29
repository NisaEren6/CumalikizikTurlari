# Cumalıkızık Turları (Turna)

* Bursa/Cumalıkızık turlarını listelediğimiz, bilet kaydı aldığımız ve iptal edilen turlardaki kişileri
görebildiğimiz basit bir web sitesi. Başta PHP ve MySQL ile yapmıştık ama ikimizin bilgisayarında da kurulum 
ve sunucu sorunları çıkınca direkt HTML, CSS ve JavaScript'e çevirdik. Veriler tarayıcıda (`localStorage`) tutuluyor.

# Kim Ne Yaptı?

**Nisa Nur Eren**
- `style.css` dosyasını yazdım, sitenin genel renklerini ve sade tasarımını ayarladım.
- `index.html` sayfasını yaptım. Tur kartları, durum etiketleri ve bilet alma formu burada. Verilerin kaybolmaması için `localStorage` kısmını da buraya ekledim.

**Minel Civan**
- `katilimci_listesi.html` sayfasını yaptım, eklenen tüm biletler ve katılımcılar tek tabloda görünüyor.
- `iptal_listesi.html` sayfasını hazırladım. İptal olan turlardaki kişileri ayrı listeliyor, bir de tabloyu direkt CSV olarak indirme butonu ekledim.

# Sonradan Eklenenler
- Tur takvimi kısmına arama kutusu eklendi (`index.html`).
- Telefondan düzgün görünmesi için mobil uyum ayarları yapıldı (`style.css`).
- Katılımcı tablosuna kayıt silme butonu eklendi (`katilimci_listesi.html`).

