================================================================================
J.A.R.V.I.S MASAÜSTÜ ASİSTANI
DETAYLI KURULUM, KULLANIM VE API ANAHTARLARI REHBERİ (v2.0.0)
================================================================================

Bu rehber, J.A.R.V.I.S'i bilgisayarında sıfır sorunla kurman, hangi özellik için
hangi API anahtarının gerektiğini bilmen ve tüm özellikleri verimli kullanman
için hazırlanmıştır.


================================================================================
1. HIZLI KURULUM VE İLK ÇALIŞTIRMA
================================================================================

1) Jarvis Kurulumu (.exe):
   - Jarvis_Setup.exe dosyasını çalıştırıp kurulumu tamamla.

2) %100 Ücretsiz Yerel Yapay Zeka (Ollama — Önerilen):
   - https://ollama.com üzerinden Ollama'yı indirip kur.
   - Komut İstemi'ni (CMD / PowerShell) açıp bilgisayarın gücüne göre bir model indir:
     * Güçlü PC (8 GB+ VRAM)         : ollama pull qwen3:8b  veya  ollama pull llama3.1:8b
     * Orta / Düşük Sistem PC (Laptop): ollama pull qwen2.5:3b  (çok hızlı çalışır)
     * Ekran Görüntüsü Analizi (Ops.) : ollama pull qwen2.5vl:7b

3) Sistem İzleme (CPU/GPU Sıcaklık & Oyun FPS — İsteğe Bağlı):
   - CPU / RAM % : Ek program gerekmez, yerleşik psutil ile otomatik okunur.
   - CPU / GPU Sıcaklık, Hotspot, VRAM :
     LibreHardwareMonitor kur -> Yönetici olarak aç ->
     Options > Remote Web Server > Run (Port 8085).
   - Oyun FPS, Frametime ve Otomatik Oyun Modu :
     RivaTuner Statistics Server (RTSS) açık olmalı.

4) Kişisel Ayarlar ve .env Konumu:
   - .exe kurulumlarında kişisel ayarlar ve API anahtarları şu dosyada saklanır:
     %APPDATA%\Jarvis\.env
     (İstersen doğrudan Jarvis içinden Ayarlar > API Anahtarları menüsünden de girebilirsin.)
   - Otomatik güncellemeler bu klasöre ASLA dokunmaz; API anahtarların,
     hafızan ve belge indeksin her güncellemede korunur.


================================================================================
2. HANGİ ÖZELLİK İÇİN HANGİ API KEY / AYAR GEREKİR?
================================================================================

Jarvis %100 yerel Ollama öncelikli çalışır. Yani hiçbir API anahtarı girmesen bile
sohbet, sesli komut, masaüstü/tarayıcı kontrolü, tablo oluşturma, yüzen metin
yardımcısı, yerel belge sohbeti (RAG), UI Automation ve mobil dokunmatik kontrol
tamamen ücretsiz çalışır.

--------------------------------------------------------------------------------
1) Yerel Sohbet, RAG, Yüzen Yardımcı, Tablo
   - Değişkenler : OLLAMA_URL (varsayılan: http://127.0.0.1:11434)
                   OLLAMA_MODEL (ör. qwen3:8b)
   - Zorunlu mu? : Hayır (Otomatik algılar)
   - Açıklama    : https://ollama.com — %100 ücretsiz ve sınırsız.

2) Hızlı Yüzen Yardımcı / Düşük Sistem Hızlandırma
   - Değişken    : OLLAMA_FAST_MODEL (ör. qwen2.5:3b)
   - Zorunlu mu? : İsteğe bağlı
   - Açıklama    : Ana sohbet büyük modelde kalırken Ctrl+Alt+C yüzen yardımcısı
                   3B modelle anında yanıt verir.

3) Yerel Ekran Görüntüsü Ajanı
   - Değişken    : OLLAMA_VISION_MODEL (ör. qwen2.5vl:7b)
   - Zorunlu mu? : İsteğe bağlı
   - Açıklama    : Görsel ekran analizi için yerel vision modeli.

4) Ses Algılama Hızı (Düşük Sistem PC)
   - Değişken    : WHISPER_MODEL (varsayılan: large-v3-turbo)
   - Zorunlu mu? : İsteğe bağlı
   - Açıklama    : Zayıf bilgisayarlarda small veya medium yaparsan ses algılama
                   3–4 kat hızlanır.

5) Bulut Yedek / Ekran Analizi / Multimodal
   - Değişkenler : GEMINI_API_KEY (veya GOOGLE_API_KEY)
                   GEMINI_MODEL (isteğe bağlı)
   - Zorunlu mu? : İsteğe bağlı
   - Açıklama    : https://aistudio.google.com/apikey — Ollama kapalıysa yedek
                   beyin ve yüksek kaliteli ekran/PDF analizi.

6) OpenAI Yedek Modeli
   - Değişken    : OPENAI_API_KEY
   - Zorunlu mu? : İsteğe bağlı
   - Açıklama    : https://platform.openai.com — Pano yardımcısı ve sohbet yedeği.

7) Çok Hızlı Bulut LLM (Groq)
   - Değişkenler : GROQ_API_KEY, GROQ_MODEL
   - Zorunlu mu? : İsteğe bağlı
   - Açıklama    : https://console.groq.com — Ücretsiz katmanlı ultra hızlı bulut yanıtı.

8) Çoklu Model Geçidi (OpenRouter)
   - Değişkenler : OPENROUTER_API_KEY, OPENROUTER_MODEL
   - Zorunlu mu? : İsteğe bağlı
   - Açıklama    : https://openrouter.ai — Tek anahtarla farklı bulut modelleri.

9) Derin Web Araştırması
   - Değişken    : TAVILY_API_KEY
   - Zorunlu mu? : İsteğe bağlı
   - Açıklama    : https://tavily.com — Yoksa yerleşik ücretsiz web araması
                   kullanılır; varsa araştırma kalitesi artar.

10) Canlı Maç Skorları & Fikstür
    - Değişkenler : API_FOOTBALL_KEY veya FOOTBALL_DATA_KEY veya GOAL_API_KEY
    - Zorunlu mu? : Sadece futbol için
    - Açıklama    : https://www.api-football.com veya https://www.football-data.org

11) Telegram Bot ile Uzaktan Kontrol
    - Değişkenler : TELEGRAM_BOT_TOKEN
                    TELEGRAM_OWNER_ID (veya TELEGRAM_CHAT_ID)
    - Zorunlu mu? : Sadece Telegram için
    - Açıklama    : Telegram @BotFather üzerinden bot token + @userinfobot
                    üzerinden kendi sayısal ID'n.

12) GitHub Depo/Bildirim + Gizli Repo Güncelleme
    - Değişken    : GITHUB_TOKEN (ghp_...)
    - Zorunlu mu? : Sadece gizli repo / GitHub komutları için
    - Açıklama    : GitHub > Settings > Developer settings > Personal access tokens.
                    Not: beratb7/asistanjarvis Public ise güncelleme için token gerekmez!

13) Google Takvim / Gmail Entegrasyonu
    - Değişkenler : GOOGLE_CREDENTIALS_FILE
                    GOOGLE_TOKEN_FILE
    - Zorunlu mu? : Sadece Google Workspace için
    - Açıklama    : Google Cloud Console'dan indirilen OAuth credentials.json dosyası.

14) Mobil Arayüz & Uzaktan Erişim
    - Değişkenler : MOBILE_PIN (varsayılan PIN)
                    MOBILE_PORT (varsayılan 8765)
                    AUTO_REMOTE_TUNNEL (1 / 0)
    - Zorunlu mu? : Hayır (Otomatik çalışır)
    - Açıklama    : Aynı Wi-Fi'de ücretsiz çalışır; dışarıdan erişim için
                    Cloudflare Tunnel açılır.

15) Otomatik Güncelleme Deposu
    - Değişken    : JARVIS_UPDATE_REPO
    - Zorunlu mu? : Hayır (Gömülü)
    - Açıklama    : Varsayılan olarak beratb7/asistanjarvis kayıtlıdır.
                    Yeni sürüm yayınlandığında Jarvis açılışta otomatik bildirir.


================================================================================
3. TÜM ÖZELLİKLER VE ÖRNEK KOMUTLAR
================================================================================

A. Sesli Kullanım & Hızlı Uyku
------------------------------
- Uyandırma: "Jarvis" diyerek komut ver. Takip soruları için 3.5 sn dinler,
  ses yoksa otomatik uyku moduna geçer.
- Anında uyku sözleri: "uyu", "bekle", "sus", "tamam", "teşekkürler",
  "sağ ol", "eyvallah", "bu kadar".

B. Tarayıcı, Çok Adımlı Site Arama ve Sekme Kontrolü
----------------------------------------------------
- "Yandex üzerinden sahibinden.com üzerinden araç ilanı aratma"
- "Yandex üzerinden elektrikli araç fiyatları araştır" (Hem tarayıcıda açar hem özet çıkarır)
- "Yandexte yeni sekme aç" / "Chromeda yeni sekme aç" / "Yandexte sekmeyi kapat"
- "Yandexten YouTube aç" / "Trendyol'u aç"

C. Tablo (Excel / LibreOffice Calc) & Metin Belgesi
---------------------------------------------------
- "Masaüstüne yeni bir excel dosyası oluşturup tablo oluşturma"
- "Masaüstünde yeni metin belgesi oluştur içine yarın toplantı var yaz"
- "Yeni metin belgesini farklı kaydettirme işlemi"

D. Mobilden Dokunarak PC Kontrolü (iPhone / Android PWA)
--------------------------------------------------------
- Telefondan Jarvis'in gösterdiği yerel IP (http://192.168.x.x:8765) veya
  Cloudflare linkini aç; iPhone'da Paylaş > Ana Ekrana Ekle ile tam ekran uygulama yap.
- 5 Sekme:
  * Hologram : Dokun-konuş
  * Sohbet   : PC <-> Telefon canlı senkron
  * Ekran    : Tam ekran HD + 90° döndürme + "Tıkla: AÇIK" ile tek tık / çift tık /
               basılı tut sağ tık + "Klavye" ile Türkçe yazma
  * Sistem   : Canlı CPU / GPU / RAM / FPS izleme
  * Kontrol  : Hızlı aksiyonlar & rutinler

E. Seçili Metin Üzerinde Yüzen Yardımcı (Ctrl+Alt+C veya Ctrl+Alt+Space)
------------------------------------------------------------------------
1. Herhangi bir uygulamada (Not Defteri, Word, WhatsApp, Chrome) bir metni fareyle seç.
2. Ctrl+Alt+C veya Ctrl+Alt+Space basıp elini tuşlardan çek.
3. Açılan sürüklenebilir pencereden Özetle, TR Çevir, EN Çevir, Düzelt, Resmi
   veya Maddeler butonuna bas (canlı akış ile ~1 sn'de yazmaya başlar).
4. "Seçimin Yerine Yaz" dersen sonuç doğrudan seçili metnin üzerine yapıştırılır.

F. Belge & Klasör Sohbeti (Yerel RAG)
-------------------------------------
- Sol menüden "Belge sohbeti (RAG)" butonuna tıkla -> Dosya Ekle
  (PDF, Word .docx, Excel .xlsx, TXT/CSV/MD) veya Klasör İndeksle.
- Pencereden veya ana sohbetten/sesle sor:
  * "Bu sözleşmedeki kritik maddeler neler?"
  * "benzin_takibi dosyasında hangi sütunlar var?"
  * "İndeksli belgeleri listele" / "Belge indeksini temizle"
- Yanıtlar %100 yerel Ollama ile üretilir ve altında Kaynaklar (dosya adı + sayfa/satır) gösterilir.

G. UI Automation (Accessibility Tree) + Numaralı Ekran Kontrolü
---------------------------------------------------------------
- "Ekrandaki butonları listele" -> Aktif penceredeki butonları ~50 ms'de listeler.
- "Düzenle ye tıkla" / "Dosya ya tıkla"
- "3434 adlı metin belgesindeki dosya sekmesine tıkla"
- "Not defterindeki düzenle menüsüne tıkla"
- "Arama kutusuna .... yaz"
- "Numaraları göster" -> Butonların üzerine numara koyar -> "3'e tıkla" -> "Numaraları gizle"


================================================================================
4. OTOMATİK GÜNCELLEME NASIL ÇALIŞIR?
================================================================================

- Jarvis her açıldığında 6 saniye sonra arka planda beratb7/asistanjarvis
  deposundaki en son sürümü kontrol eder (istersen Ayarlar > Güncelleme Kontrolü
  butonundan anında kontrol edebilirsin).
- Yeni sürüm varsa "Şimdi Otomatik Güncelle" penceresi açılır; tek tıkla yeni
  sürümü indirip sessizce günceller ve kendini yeniden başlatır.
- Kişisel ayarların (%APPDATA%\Jarvis\.env), API anahtarların, belleğin ve
  indeksli belgelerin güncelleme sırasında asla silinmez.


================================================================================
5. ÖRNEK %APPDATA%\Jarvis\.env ŞABLONU
================================================================================

# --- %100 ÜCRETSİZ YEREL AYARLAR (ÖNERİLEN) ---
OLLAMA_URL=http://127.0.0.1:11434
OLLAMA_MODEL=qwen3:8b
OLLAMA_FAST_MODEL=qwen2.5:3b
WHISPER_MODEL=large-v3-turbo
# Zayıf PC için üstteki satırı WHISPER_MODEL=small yapabilirsin

# --- MOBİL ARAYÜZ ---
MOBILE_PIN=1234
MOBILE_PORT=8765
AUTO_REMOTE_TUNNEL=0

# --- OTOMATİK GÜNCELLEME (VARSAYILAN GÖMÜLÜDÜR) ---
JARVIS_UPDATE_REPO=beratb7/asistanjarvis

# --- İSTEĞE BAĞLI BULUT / SERVIS ANAHTARLARI ---
# GEMINI_API_KEY=
# OPENAI_API_KEY=
# GROQ_API_KEY=
# TAVILY_API_KEY=
# API_FOOTBALL_KEY=
# GITHUB_TOKEN=

================================================================================
6.TELEFONDAN UZAKTAN KONTROL VE CANLI EKRAN İZLEME (ÜCRETSİZ & SINIRSIZ)
================================================================================
Bilgisayarınızı ev dışından da iPhone veya Android telefonunuzdan tam

ekran uygulama gibi kontrol edebilirsiniz.



A) Bilgisayarda tek seferlik sınırsız tünel kurulumu (Cloudflare Tunnel):

   1) PowerShell'i açıp şu komutu çalıştırın:

        winget install Cloudflare.cloudflared

      (Ücretsizdir, trafik/GB limiti yoktur, hesap gerektirmez.)

   2) Jarvis'i açıp sol alttaki Ayarlar (dişli) simgesine tıklayın.

   3) "Eşleştirme Kodu" kutusuna sadece sizin bileceğiniz benzersiz bir

      kod yazıp "Kodu Kaydet" deyin (ör. ahmet-pc-8492).

   4) "Jarvis açıldığında uzaktan bağlantıyı (Dış Ağ Tüneli) otomatik

      başlat" kutusunu işaretleyin.

   5) "Dış Ağ Tüneli Başlat (Cloudflare)" butonuna basın.



B) Telefona tam ekran uygulama olarak ekleme (iPhone & Android):

   1) Telefonunuzun tarayıcısında (iPhone'da Safari) şu sabit adresi açın:

        https://beratb7.github.io/asistanjarvis/

   2) Safari'de Paylaş -> "Ana Ekrana Ekle" (Android'de "Ana ekrana ekle")

      seçeneğine dokunun.

   3) Ana ekranda oluşan J.A.R.V.I.S simgesini açıp bilgisayarda

      belirlediğiniz Eşleştirme Kodunu bir kez girin ve "Kaydet ve Bağlan"

      deyin.



* Güvenlik Notu:

  - Eşleştirme Kodu olarak "jarvis" veya "1234" gibi kolay tahmin edilen

    kelimeler yerine benzersiz bir kod seçin.

  - Mobil erişim PIN kodunu Ayarlar'dan kendi kişisel PIN'inizle değiştirin.



* Canlı Ekran İpuçları:

  - Tam ekranda "90°" tuşuyla ekranı yatay moda alabilir, çubuklar 2,4 sn

    sonra otomatik gizlenince tam kenarsız izleyebilirsiniz.

  - "Akıcı HD" (yüksek FPS), "HD Net" (4:4:4 keskin yazı) ve "Ultra 2K"

    modları arasında tek dokunuşla geçiş yapabilirsiniz.

  - "Tıkla: AÇIK" moduyla ekrana dokunarak PC'de tıklama, çift tıklama,

    basılı tutarak sağ tık ve Türkçe klavye yazımı yapabilirsiniz.



================================================================================
7. SIK KARŞILAŞILAN SORUNLAR VE HIZLI ÇÖZÜMLER
================================================================================

- Düşük sistemli PC'de yavaşlık:
  .env dosyasına WHISPER_MODEL=small ve OLLAMA_FAST_MODEL=qwen2.5:3b ekle;
  Ollama'da 3B/4B bir model kullan.

- Yüzen yardımcı (Ctrl+Alt+C) bir uygulamada çalışmıyor:
  O uygulama Yönetici olarak açılmış olabilir; Jarvis'i de Yönetici olarak çalıştır.

- CPU / GPU sıcaklıkları görünmüyor:
  LibreHardwareMonitor'ü Yönetici olarak açıp
  Options > Remote Web Server > Run (port 8085) seçeneğini aktif et.

- Güncelleme "Release bulunamadı (404)" hatası veriyor:
  GitHub'da henüz yayınlanmış bir Release yoktur veya depo Private'tır.
================================================================================
