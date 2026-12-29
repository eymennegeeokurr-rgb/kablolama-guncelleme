# ⚡ Elektrik Proje Asistanı

AutoCAD'de elektrik projesi çizen mühendis ve teknikerler için kapsamlı bir eklenti: linye çizimi, kablo metrajı, sembol sayımı, yangın algılama, kablo tavası, aydınlatma hesabı, gerilim düşümü, keşif ve hakediş — tek araçta.

**AutoCAD 2019 – 2027** ile çalışır.

## ⬇️ İndir

**[KablolamaAsistani_Setup.exe (en son sürüm)](https://github.com/eymennegeeokurr-rgb/kablolama-guncelleme/releases/latest/download/KablolamaAsistani_Setup.exe)**

Kurulumdan sonra AutoCAD'i açın; eklenti otomatik yüklenir. Menü için komut satırına **KABLOLAMAASISTANI** yazın. İlk açılışta 15 gün ücretsiz deneme başlar.

> Windows "Bilgisayarınızı korudu" derse: *Daha fazla bilgi → Yine de çalıştır*. Uygulama güvenlidir; bu, yeni/imzasız uygulamalara Windows'un verdiği standart uyarıdır.

---

# 📜 Sürüm geçmişi

## Sürüm 2026.12.29.2330 — 29 Aralık 2026

- AutoCAD 2021–2024'te yangın loop adreslemesinin (yanlış sıra / etiket yeri / cihaz tipi) ve bazı araçların hatalı çalışmasına yol açan sorun giderildi. Kod koruması yalnızca lisans bölümüne uygulanacak şekilde yeniden düzenlendi; programın geri kalanı etkilenmez.

---

## Sürüm 2026.12.26.2354 — 26 Aralık 2026

- Montaj Ölçüleri sayfası sadeleşti ve şeritle aynı oldu: Ölçülendir düğmesi (priz / anahtar duvardan, armatür / dedektör tavandan), duvar sembolleri için Duvardan Ayrı / Zincir seçimi, Tavan Elemanları, Ölçü Stili, Son ölçülendirmeyi geri al (duvar + tavan), Ölçüleri Sil. Kullanılmayan eski tavan ayarları ve ölçülecek katman seçimleri kaldırıldı; ölçü bitince sonuç sekmesine geçilmiyor.

---

## Sürüm 2026.12.20.2313 — 20 Aralık 2026

## Otomatik ölçülendirme (yenilendi)
- Şeritte tek düğme: Cihaz & Sembol bölümünde **Ölçülendir**. Sembolleri seçin (her cinsten bir tane yeter, aynı adlı kopyalar otomatik gelir): priz / anahtar / data / TV duvardan, armatür / spot / dedektör tavanda ölçülür. Okun altında: Duvardan Ayrı, Zincir, Tavan Elemanları, Ölçü Stili, Ölçüleri Sil
- Duvar sembolleri iki modelle ölçülür: **Duvardan Ayrı** (her priz köşeden ayrı ölçü, kısa olan duvara yakın, kademeli: 73 cm, 165 cm, 270 cm; karşı duvara 1,2 m'den yakın olan o duvardan) ve **Zincir** (köşe → priz → priz → köşe; her H yüksekliği ayrı zincir, başında H etiketi). Alt alta duran farklı yükseklikteki semboller tek ölçü alır
- Montaj yüksekliği bloktaki H bilgisinden okunur (H:110, H=110 cm, 1100 mm); boşsa tahmin edilmez, uyarılır. Blok H'yi zaten gösteriyorsa tekrar yazılmaz
- Yeni **Ölçü Stili** penceresi (KA_OLCU_STIL): yazı boyu, yazı ve çizgi rengi, ok tipi (dolu ok, nokta, eğik çizgi) ve boyu, sembolden çıkan uzatma çizgisi, 'cm' eki, satır aralığı, duvar ölçüsü yöntemi. Çizimin DIMSTYLE'ı değişmez; ayarlar kalıcıdır
- Tavan elemanları proje usulü aks ölçüsüyle: ölçü sembolün merkezinden geçer, her sıra ve sütun duvardan duvara tek zincir. Spotta dairenin merkezi esas alınır; sonradan eklenen dedektör / hoparlör aynı akstaki zincire katılır
- Referanslar sahada ölçülebilir yerlerden: yalnız sembolün baktığı duvar yüzü; kapı / pencere boşluğu blok silinmiş olsa da kasalarından tanınır (köşeye dayalı kapı dahil), ölçü yan odaya geçmez; kolon ve kiriş katmanı varsa onların yüzünden ölçülür; etanj / lineer armatür duvar dibinde olsa da tavan elemanı sayılır
- Ölçüler sembolün, başka ölçünün ya da duvarın üstüne binmeyecek yere konur; yeniden çalıştırınca tekrar konmaz, eskisi güncellenir. Uzatma çizgileri her zaman sembolden çıkar (çizimin stilinde sabit boylu uzatma açık olsa da). Ölçü bitince sonuç sayfası açılmaz, ekranda kalırsınız
- Şeritteki karışık ölçü satırları (Yalnız yatay / düşey, Duvara göre, Montaj ölçüsü vb.) kaldırıldı; yalnız gerçekten kullanılan yöntemler kaldı

## Şerit
- Şerit 5 panelde, proje iş sırasına göre: Altlık & Hazırlık, Cihaz & Sembol Yerleşimi, Hat-Tava & Bağlantı, Mühendislik Hesapları, Metraj-Keşif & Yönetim. Büyük düğmeler açılır: basınca en sık iş, okta çeşitleri. Her bölümün kendi rengi var
- Yeni komutlar: Altlığı Soldur (mimariyi griye çek / geri al), Birim & Ölçek (mm / cm / m + sembol ölçeği), Katman Şablonu (semboller kendi katmanına), Otomatik Etiketle (L1, L2 ... + kablo), Odaya Dizi, LISP Yöneticisi
- Şeritten başlayan işlem bitince ana programı açmadan küçük bir sonuç penceresi çıkar (ESC ile kapanır); hesaplar küçük Hesaplamalar penceresinde açılır

## Linye, pano ve tek hat
- Çizimi programa tanıt: armatür ve buat önünde boşlukla biten hatlar linyeye bağlanıyor, kablo metrajı eksik çıkmıyor; 6BKDP gibi pano yazıları etiketten okunuyor, P4-2 gibi priz linyeleri pano sanılmıyor
- Kontaktörden çalışan linyeler (A1k, A5k ...) tanınıyor: A1 ile A1k aynı kontaktöre girer, kontaktör toplam güce göre seçilir; cetvelde ve tek hatta KM ile gösterilir
- Linye sigortası artık 6 A seçilmiyor: aydınlatma en az 10 A, priz en az 16 A; güç arttıkça sigorta kendiliğinden büyür

## Arayüz
- Eski panelde kalan özellikler yeni arayüze taşındı: Lisans yönetimi, bildirim listeleri, yazıya göre / blok olmayan sembol sayımı, sadece elektriği göster, ölçülecek katman seçimi, çizim kayıtlarına elle satır ekleme
- Bildirimlerim geri geldi: gönderdiğiniz hata / öneri bildirimlerini ve cevapları Destek bölümünden görebilirsiniz
- Sonuç listesinden bir sembole / cihaza / tavaya gidince yeri kırmızı halkayla 8 saniye işaretlenir; BIM / Revit ve Ayarlar > Program sayfaları yenilendi; Raporlar'a Yazdır / PDF; tekrar eden düğmeler kaldırıldı

---

## Sürüm 2026.12.20.117 — 20 Aralık 2026

## Düzeltmeler

- Küçük modül penceresinde ve küçük sonuç kartında çarpıya (✕) basınca pencere kapanmıyordu

- Duvar linyesinde armatür ve cihaz gücü sıfır yazılıyordu; artık bağlı cihazlardan toplanıyor
- Yazdır tüm projeyi tek sayfaya sığdırıyordu, yazılar okunmuyordu (Alan seç eklendi)
- Yan yana tavada KA ve ZA genişlik etiketleri bazı kenarlarda üst üste biniyordu (KA artık hep kendi tarafında)
- Kapalı yan yana tava döngüsünün başlangıç köşesine yanlış "ATLAMA" yazılıyordu (iki kez, üst üste)
- Sembol sayımı başka çizime geçince önceki çizimin sayımını hatırlıyordu
- Dedektör oda özeti küçük odalarda yan odaya taşıyordu (artık iki satır, odaya sığar)
- Linye no yeni çizimde önceki çizimden devam ediyordu (artık o panonun en büyük no + 1)
- Yeni çizimde ilk kez oluşturulan tava katmanları katman listesine yazılmıyordu (tava, kavşak parçası ve metraj yanlış katmana düşebiliyordu)

---

## Sürüm 2026.12.18.2359 — 18 Aralık 2026

- Yangın kabloyla adresleme: Class-A loop (panelden çıkıp panele dönen kablo) artık doğru yönden adreslenir; son cihazdan panele dönüş boyu ayrıca gösterilir.
- Yangın loop metrajı artık gerçek kablo boyunu verir: cihaz giriş/çıkış payı, buton-siren gibi duvar cihazlarında iniş payı, panel payı ve fire eklenir (Yangın → Ayarlar'dan değiştirilebilir).
- Yangın adresleme: başka çizime geçince "Başlangıç no" o çizime göre ayarlanır, önceki çizimden kalmaz.
- Yangın etiketlerinde mahal adı daha çok oda yazısından bulunur (üretim alanı, atölye, mağaza, derslik, laboratuvar, yemekhane, jeneratör/pompa/UPS odası vb.).
- Son İşlemler listesinde "Kabloyla adresle" işlemi doğru adıyla görünür.

---

## Sürüm 2026.12.16.46 — 16 Aralık 2026

- Duvar Hizalı Linye: prizden prize atlamalar artık görünür. Prizin bağlantı noktası duvar çizgisinde olduğu için atlama hattı duvarın üstüne biniyor ve görünmüyordu. Hat artık duvardan 15 cm içeride, duvara paralel gider; prize 45° çapraz girer, sonraki prize de çapraz çıkarak devam eder (aradaki prizde "V" şeklinde). Demetten ilk prize inen hat da aynı şekilde çapraz bağlanır.
- Duvar Hizalı Linye: linye numarası dairesi artık prizin oda tarafına (sembolün durduğu tarafa) yazılır; duvarın arkasına, komşu odaya düşmez.

---

## Sürüm 2026.12.16.30 — 16 Aralık 2026

- Duvar Hizalı Linye (KA_DUVAR_LINYE) yeniden yazıldı. Otomatik güzergâh arama (kapı bulma, duvar takibi) bazı projelerde hattı odaların içinden ya da binanın dışından dolaştırıyordu; kaldırıldı. Artık güzergâhı siz belirliyorsunuz, tekrar eden ve zahmetli kısmı program yapıyor:
- Kullanım: 1) Panoya tıklayın. 2) Güzergâhı köşe köşe tıklayarak hatların dağılacağı yere kadar (örneğin mahal / oda önü, koridor üzerinden) çizin ve Enter'a basın. Çizim sırasında hat ORTHO gibi yatay ya da dikey uzar, köşe yalnız tıklanınca oluşur (fare titremesi hat bozmaz); G son köşeyi geri alır, nesne yakalama komut süresince kapalıdır. 3) Her linyenin prizlerini sırayla seçin: Enter sonraki linyeye geçer, hiçbir prize tıklamadan Enter hepsini çizer.
- Demet: Bütün linyeler çizdiğiniz güzergâh boyunca 5 cm aralıkla yan yana, paralel gider; köşelerde birlikte döner. Güzergâhın sonunda (mahal önünde) her linye kendi ilk prizinin hizasında ayrılıp prize dik bağlanır. Şerit sırası, ayrılan hatlar birbirini kesmeyecek şekilde kendiliğinden seçilir (erken ayrılan dışta).
- Atlamalar: Aynı linyedeki diğer prizlere güzergâh sonuna yakından uzağa sırayla dik açılı atlama çizilir.
- Linye numarası: Her linyenin numarası ilk prizinin yanında daire içinde yazılır, hattan daireye kısa bir çizgiyle bağlanır; daire, diğer hatlardan uzak tarafa konur.
- Her hat eskisi gibi seçili kablonun katmanında çizilir, kablo / pano / linye bilgisi hatta yazılır; metraj, tek hat şeması ve pano yükleme cetveli bu linyeleri görür. Sonda "Tamam / Geri al" sorulur.
- Güncelleme bildirimi kısaldı: programdaki "yeni sürüm var" penceresinde artık en fazla 4 kısa madde görünür, kalanı "+ N iyileştirme daha" olarak özetlenir. Ayrıntılı değişiklik listesi bu sayfada (GitHub sürüm notları) durur.

---

## Sürüm 2026.12.8.2131 — 8 Aralık 2026

Çeşitli iyileştirmeler ve hata düzeltmeleri.

---

## Sürüm 2026.12.7.1935 — 7 Aralık 2026

- Butonların yanlış çalışması düzeltildi; kararlılık iyileştirildi
- Yangın adresleme ve çizimde bazı hatalar giderildi (katman / eKeyNotFound)
- Elektrik hesaplamaları bölümü eklendi

---

## İlk kapsamlı sürüm — 29 Kasım 2026

- YENİ: Yapay Zeka Asistanı (KA_ASISTAN) – "kaç priz var", "hataları bul" deyin
- YENİ: AutoCAD şeridinde "Elektrik Asistanı" sekmesi (KA_MENU)
- YENİ: Keşifte "Yapay Zeka ile Tanı" ve sayımda "Elektrik olmayanları çıkar"
- Tava metrajı düzeltildi (multiline / dikdörtgen / çift çizgi, asma tavan karışmıyor)
- Mimari altlık ve mobilya blokları artık sayılmıyor
- YENİ: Projeyi Hafiflet (KA_TEMIZLE) – tek tıkla kopya, purge, ölçek listesi, denetim
- YENİ: Altlığı Sadeleştir (KA_SADELESTIR) – duvar, kapı, cephe kalsın; mobilya, mekanik gitsin
- Sadeleştir: semboller adından değil şeklinden tanınıyor ("Örnekten koru / sil")
- KA_TEST genişletildi; uyarılar programın kendi penceresinde

## 🤖 Yapay Zeka Asistanı (YENİ)
- **Yapay Zeka Asistanı (KA_ASISTAN):** "kaç priz var", "kablo metrajı çıkar", "tava metrajı", "hataları bul" deyin; bölge seçip Enter'a basın, sonuç liste olarak gelir
- **Hataları bul:** çift sembol, kırpılmış blok, bloksuz sembol, kesitsiz kablo, bağlantısız eleman ve kablo kuralı ihlalleri; bulguya tıklayınca çizimde o noktaya gider
- **İşlem başlatma:** "yangın adresleme yap", "tava çiz" gibi isteklerle ilgili işlem doğrudan açılır; genel elektrik soruları da sorulabilir
- **Yapay Zeka ile Tanı:** keşif ekranında tanınmayan blokları yapay zeka sınıflandırır, onaylanan kararlar hatırlanır (çizim gönderilmez, sadece blok ve katman adı)
- **Kesintisiz yapay zeka:** birden fazla yapay zeka tanımlı; birinin kotası dolarsa sıradaki otomatik devreye girer

## 🧹 Projeyi Hafiflet (YENİ)
- **Projeyi Hafiflet (KA_TEMIZLE):** şeritte Program bölümünde ya da asistana "projeyi hafiflet" yazarak; önce ne kadar gereksiz veri olduğunu gösterir, işaretlediklerinizi tek tıkla temizler
- **Temizlenenler:** üst üste kopya blok / çizgi / yazı, sıfır boylu ve boş nesneler, kullanılmayan blok-katman-çizgi tipi-stil tanımları (iç içe dahil), gereksiz uygulama kayıtları (RegApp), boş gruplar, şişmiş ölçek listesi, AUDIT onarımı
- **Güvenli:** temizlikten önce dosyanın yedeği aynı klasöre alınır, U ile geri alınır; XREF'lere ve kullanımdaki dinamik bloklara dokunulmaz

## 🏗 Altlığı Sadeleştir (YENİ)
- **Altlığı Sadeleştir (KA_SADELESTIR):** mimari altlıktaki katmanlar kendiliğinden ayrılır: elektrik, duvar / kolon, kapı / pencere, cephe / cam / korkuluk, aks / merdiven, mahal adları KALIR; mobilya, sıhhi tesisat, mekanik / HVAC / sprinkler, alçıpan / asma tavan detayı, ölçü / tarama, peyzaj / statik GİDER
- **Kendiniz seçin:** her kategoriyi ya da tek tek katmanları değiştirebilir, çizimde nesnelere tıklayarak (blok içindekiler dahil) "seçtiklerim kalsın / gitsin" diyebilirsiniz
- **Plan bloklarını aç:** iç içe gelen plan / altlık blokları (çizimdeki boyutu 4 m'den büyük olanlar) tek tıkla patlatılır; armatür, dedektör, kapı gibi semboller ne kadar ayrıntılı çizilmiş olursa olsun patlatılmaz. İşlem sonunda içe içe blok kalıp kalmadığı söylenir, kaldıysa tekrar açmayı önerir. Açılan blokların parçaları bloğun katmanını alır
- **Örnekten türünü sil:** temizlikten sonra kalan sprinkler, menfez, mobilya gibi şeylerden birine tıklayın; aynı ŞEKİLDE olanların hepsi çizimin her yerinden (plan / daire bloklarının içi dahil) silinir. Sembol adına değil çizimine bakılır: 1+1, 2+1 dairelerde farklı adla bloklanmış, ya da bloksuz (çizgi + daire) çizilmiş kopyalar da bulunur. Silmeden önce kaçının aynı adla, kaçının farklı adla, kaçının bloksuz bulunduğu gösterilir. Elektrik sembolüne tıklanırsa uyarır, eşleşen elektrik sembollerine dokunulmaz
- **Örnekten koru (YENİ):** Revit'ten gelen çizimlerde adı anlamsız olduğu için ("...PLANI$0$A$C2f79a986") elektrik sayılmayan dedektör, armatür gibi sembollerden birine tıklayın; aynı şekildeki tüm kopyalar "E-KORUNAN-..." katmanlarına alınır, sadeleştirmede gizlenmez ve silinmez. Renkleri, çizgi tipleri değişmez. Korunan semboller hatırlanır, aynı firmanın sonraki çizimlerinde de korunur
- **Önce önizleme:** gidecekler önce sadece gizlenir (hiçbir şey silinmez); beğenirseniz "Kalıcı sil" — yedek alınır, U ile geri alınır. Elektrik katmanları ve sembol bloklarının içi korunur. Asma tavan, mekanik gibi gidecek bir katmanda elektrik sembolü de varsa, önizleme ve silmeden önce semboller (ve sembollerin o katmandaki parçaları) kendiliğinden "E-KORUNAN-..." katmanına alınır (renk / çizgi tipi aynı); katmanın geri kalanı tamamen gizlenir / silinir. Eskiden böyle katmanlar hiç gizlenmiyordu ve asma tavan çizimde kalıyordu. Kalıcı sil, önizlemede ne gizlendiyse onu siler: asma tavan karolajı, profil gibi küçük blokların içindeki parçalar da gider (eskiden kalıcı silden sonra gizlenen asma tavan geri geliyordu); elektrik sembollerinin iç içe alt parçaları korunur

## 🎀 AutoCAD Şeridi (YENİ)
- **"Elektrik Asistanı" şerit sekmesi:** tüm menüler AutoCAD şeridinde; "Şeridi Düzenle" ile istediğiniz işlemleri öne alın, istemediklerinizi gizleyin
- **Şerit modu:** AutoCAD açılışında program penceresi gelmez, sadece şerit yüklenir; görünüm KA_MENU komutuyla değiştirilir (Şerit / Sol / Sağ / Üst / Serbest)

- **Sonuç sayfası:** şeritten başlatılan işlem (sembol say, keşif...) bitince sadece sonuç sayfası kendi penceresinde açılır, program açılmaz; ESC ile kapanır. Çizim, metraj, yangın adresleme kendi sonuç penceresini açar; sonuç olmayan ya da iptal edilen işlemde hiçbir şey açılmaz. "İşlemden sonra sonuç penceresi aç" ayarı kapalıysa açılmaz

## 🛠 Düzeltmeler
- **Tava metrajı:** multiline (MLINE), iki kenar çizgisi ya da taranmış dikdörtgenle çizilmiş tavalar artık doğru ölçülüyor; metraj 2 kat ya da eksik çıkmıyor, olmayan genişlik (ör. 250) görünmüyor
- **Lento / duvar koruması:** mimari altlık katmanındaki taramasız ya da duvar taramalı dikdörtgenler ve multiline'lar tava sayılmıyor; "olası tava" olarak ayrı gösteriliyor, onaylarsanız metraja katılıyor
- **Tava parçaları:** dirsek, T ve artı geçiş bloklarının içindeki çizgiler artık kablo metrajına eklenmiyor
- **Revit çizimleri:** cephe paneli, kot işareti, korkuluk, aks başlığı gibi mimari elemanlar artık elektrik keşfine girmiyor
- **Kablo cinsi toplamı** keşif metrajıyla birebir tutarlı; **bölge hakedişi** parçalarının toplamı bütüne eşit
- **Revizyon karşılaştırma:** dış referanslı (Xref) dosyalar doğru okunuyor
- **Uyarı pencereleri:** sorti fazlası, gerilim düşümü, veri kablosu mesafe uyarıları artık Windows kutusu yerine programın kendi penceresinde
- **Hataları bul:** mimari / mobilya bloklarının (lük, kutu profil, kapı kolu vb.) üst üste kopyaları artık elektrik hatası olarak gösterilmiyor
- **Superpoze / mimari altlık katmanları:** adında "Elektrik" geçse bile bu katmanlardaki mimari bloklar keşfe, çizgiler kablo metrajına girmiyor; adı elektrik olan semboller (spot, priz...) sayılmaya devam ediyor
- **Sayımda "Elektrik olmayanları çıkar":** asistanın sayım listesinde kapı, profil, mobilya gibi alakasız blokları işaretleyip çıkarabilirsiniz; karar kalıcıdır, sonraki sayım ve keşiflerde de sayılmazlar
- Kapı kasası, pervaz, kapı kolu, kutu / köşe profil, lük, mobilya gibi mimari parçalar artık sembol olarak sayılmıyor
- **Kablo cinsi metrajı:** çok katmanlı, mimarisi blok içinde gelen büyük projelerde kablo cinsi tablosunun boş çıkması düzeltildi (mimari çizgiler kablo hesabına alınmıyor)
- **Asma tavan ≠ tava:** "ASMA TAVAN" adlı katmanlardaki dikdörtgenler ve bloklar artık kablo tavası sayılmıyor (TAVAN kelimesi TAVA ile karışıyordu)
- **Keşifte yanlış sayılanlar azaldı:** 4 m'den büyük bloklar (plan / cephe / grup bloğu) sembol sayılmıyor; kuru duvar parçaları (DLS_, metal profil, vida, dübel) ve çekirdek / ahşap / ses bariyeri / akustik katmanları elektrik sayılmıyor
- Metrajı 0 olan satırlar listelerden kaldırıldı

## 🧪 Kendi Kendini Test (YENİ)
- **KA_TEST:** programın tüm ana bölümlerini açık çizimde dener, masaüstüne rapor yazar; sorun bildirirken bu raporu ekleyin
- **KA_TEST genişletildi (8 yeni bölüm):** tekrarlanabilirlik, keşif veri kalitesi (anlamsız adlı / mimari / dev boy semboller, çizim birimi, dışarıda kalan priz-anahtar, standart dışı tava), yangın adres çakışmaları, asistan anlama testi, şerit düğmelerinin kontrolü, kablo kataloğu ve kesit seçim motoru, dosya / ayar kontrolü, sunucu bağlantısı
- **KA_TEST güvenliği:** rapor her adımdan önce masaüstüne kaydediliyor; AutoCAD kapanırsa testin hangi adımda kaldığı görünüyor. Şerit kontrolü artık panel sayfalarına tıklamıyor Diskten okuma testi en sona alındı ve çökerse hangi nesnede çöktüğünü gösteren iz dosyası (KA_TEST_iz.txt) yazıyor
- **Büyük projelerde çökme düzeltildi:** keşif birkaç kez üst üste çalıştırıldığında (bölge / hakediş / KA_TEST) sembol önizlemeleri belleği doldurup AutoCAD'i kapatıyordu; önizlemeler artık bellek tüketmeyen vektör çizim
- **Çökme düzeltmesi:** taramalı (hatch) tava içeren çizimler diskten okunurken (Revizyon Karşılaştırma, KA_TEST) AutoCAD'in kapanması giderildi; açık çizim test sırasında geçici kopyasından okunuyor

---

<details><summary>Geliştirici notu — otomatik güncelleme ve yayınlama</summary>

Kurulu programlar AutoCAD açıldıktan ~20 sn sonra `releases/latest/download/surum.txt` adresine bakar; yeni sürüm varsa Setup arka planda indirilip AutoCAD kapanınca sessizce kurulur. Yeni sürüm: `Kurulum\PaketOlustur.bat`. Değişiklik notu: `Kurulum\NotEkle.bat`. Bu sayfa her yayında otomatik güncellenir.

</details>
