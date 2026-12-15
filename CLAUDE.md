# Avukatlık Bürosu Web Sitesi

## Proje Bağlamı

Türkiye'de faaliyet gösteren, 3 avukatlı bir avukatlık bürosu için kurumsal tanıtım sitesi.
Statik, içerik odaklı, düşük etkileşimli. E-ticaret yok, kullanıcı hesabı yok.

**Stack:** Next.js 15 (App Router, SSG) + TypeScript + Tailwind CSS
**Deploy:** Vercel
**Diller:** Türkçe (varsayılan) + İngilizce

---

## ⛔ MUTLAK KISITLAR — TBB Reklam Yasağı Yönetmeliği

Bu site, Türkiye Barolar Birliği Reklam Yasağı Yönetmeliği'ne (RG 21/11/2003-25296,
son değişiklik RG 09/08/2024-32627) tabidir. Aşağıdaki kurallar **pazarlama tercihi
değil, hukuki zorunluluktur**. İhlali müvekkil avukat hakkında re'sen disiplin
soruşturması açılmasına yol açar.

### Bu içerikleri ASLA üretme, önerme veya iskelete ekleme:

- ❌ Referans / müvekkil listesi, müvekkil logosu, "çalıştığımız kurumlar"
- ❌ Müvekkil yorumu, testimonial, yıldız/puanlama, Google review embed
- ❌ Kazanılmış dava sayacı, başarı oranı, "X milyon TL tazminat kazandık"
- ❌ "Uzman", "uzmanlık", "specialist", "expert" kelimeleri (hiçbir dilde)
      — **tek istisna aşağıda, "Onaylanmış istisna" bölümünde.**
- ❌ "Türkiye'nin en iyi", "lider", "öncü", "#1", "güvenilir marka" gibi üstünlük iddiaları
- ❌ Emekli hâkim/savcı/noter, bilirkişi, milletvekili, marka-patent vekili gibi sıfatlar
- ❌ Geçmiş veya mevcut kamu görevi / siyasi parti görevi bilgisi
- ❌ "Ücretsiz ön görüşme", "hemen ara", "hukuki sorunuzu sorun" tarzı CTA
- ❌ Canlı destek widget'ı, chatbot, WhatsApp float button
- ❌ Google Ads / Analytics remarketing / dönüşüm takibi / piksel
- ❌ Fiyat listesi, paket, "danışmanlık ücreti"

### SEO kısıtları (Madde 7/e):

- ❌ Anahtar kelime içeren slug: `bosanma-avukati-istanbul` YASAK →
      `faaliyet-alanlari/aile-hukuku` doğru
- ❌ Anahtar kelime içeren alt alan adı, gizli metin, keyword stuffing
- ❌ Sıralama amaçlı schema markup, backlink kurgusu, yönlendirme kısa yolları
- ✅ Nötr, açıklayıcı `<title>` ve `<meta description>`
- ✅ Temiz semantik HTML ve erişilebilirlik — serbest

### İzin verilen içerik (Madde 7/d — bu liste kapalıdır):

Avukat başına yalnızca: ad-soyad, hukuk alanındaki akademik unvan, fotoğraf,
TBB ve baro sicil numarası, mesleğe başlama tarihi, mezun olduğu üniversite,
bildiği yabancı diller, büro adresi, telefon, faks, e-posta, KEP adresi.

Ek olarak: **uzmanlık anlamına gelmemek kaydıyla** büronun faaliyet gösterdiği
alanlar hakkında nötr bilgi verilebilir.

### ⚠️ Onaylanmış istisna: "Uzman Arabulucu"

Müvekkil, uyarıldıktan sonra **19 Ağustos 2026 tarihinde** arabuluculuk sicil
satırında "Uzman Arabulucu" (EN: "Expert Mediator") ifadesinin kullanılmasını
ve yukarıdaki "uzman" yasağının bu tek nokta için geçersiz kılınmasını yazılı
olarak onayladı.

#### ⚠️ Kapsam 24.08.2026'da GENİŞLETİLDİ

İstisna başlangıçta yalnızca "Sicil Bilgileri" bölümündeki arabuluculuk
sicil satırının etiketi için verilmişti ve sayfa başlıklarını açıkça
dışarıda bırakıyordu:

```
Uzman Arabulucu    Sicil no: 29720 · 2022 yılından bu yana
```

Kullanıcı, bu sınır kendisine hatırlatıldıktan sonra **24 Ağustos 2026**
tarihinde sicil bölümünün tamamen kaldırılmasını ve terimin **ad
bloğundaki unvan satırına** taşınmasını talimatlandırdı. Güncel yayın
konumu `/ekibimiz` kartları ile `/ekibimiz/[slug]` başlık bloğudur:

```
Berkay Koçak, LL.M.                    Berkay Koçak, LL.M.
Avukat · Uzman Arabulucu · Ortak       Attorney at Law · Expert Mediator · Partner
```

Sicil numarası ve yıl **artık hiçbir yerde gösterilmiyor** — yani terim,
onu belgeleyen sicil kaydı olmadan duruyor. Bu, ilk onayın gerekçesini
zayıflatan bir noktadır; sapma tablosu 10. satırda kayıtlıdır.

**Yeni sınır.** Kelime yalnızca yukarıdaki unvan satırında geçer. Bunun
dışında **hiçbir yerde** kullanılmaz: faaliyet alanı açıklamalarında,
tanıtım paragraflarında, `<title>` ve meta açıklamalarda, alt metinlerde
değil. Hangi hukuk alanlarında uzman arabulucu olunduğu bilgisi de
alınmadı.

**15.12.2026 — üçüncü kişi.** Kullanıcı talimatıyla "Uzman Arabulucu" / "Expert
Mediator" etiketi Türkan İrem Yalçın'ın unvan satırında da kullanılıyor
(`Team.titles.mediatorRegistered`; sapma 16). Müvekkilin yukarıdaki yazılı onayı
yalnızca Berkay Koçak ve Alper Örnek içindi, **bu kişi için belgeli bir onay
yoktur** ve müşterinin kendi TR metni "Arabulucu" diyordu. Kelime yine yalnızca
unvan satırında geçer. Geri alınırsa yalnızca `mediatorRegistered` etiketi
(TR "Arabulucu", EN "Mediator") değiştirilir.

Bu istisna müvekkilin kararıdır; **baro görüşü alınması önerilir** ve
kapsam genişlemesiyle bu öneri daha da önemlidir. Geri alınırsa
`content/avukatlar.json` içindeki `titles` verisi korunur, yalnızca
`messages/*.json` içindeki `Team.titles.mediator` etiketi "Arabulucu" /
"Mediator" olarak değiştirilir.

---

### 📋 Kaydedilen sapmalar

Aşağıdaki içerik, yukarıdaki yasaklarla **çeliştiği hâlde** sitede canlıdır.
Hepsi müşterinin `kaynak/icerik/www.kso.av.tr tasarım.pdf` dosyasındaki kendi
metnidir ve kullanıcının açık talimatıyla **değiştirilmeden** uygulanmıştır.

**Yukarıdaki yasaklar yürürlüktedir.** Bu bölüm kuralı gevşetmez, yalnızca
bilinen sapmaları kayda geçirir. Yeni bir metin aynı kelimeleri içeriyorsa
yine işaretlenip sorulmalıdır. Baro görüşü alınması önerilir; sapma geri
alınırsa yalnızca `content/avukatlar.json` içindeki ilgili metin düzeltilir,
kod değişmez.

| # | Konum | TR | EN | Çeliştiği kural | Tarih |
|---|---|---|---|---|---|
| 1 | `content/avukatlar.json` → Alper Örnek, biyografi §1 | "usul **uzmanlığını** ticari ve kurumsal riske ilişkin uygulamalı bir kavrayışla birleştirmektedir" | "combining procedural **expertise** with a practical understanding of commercial and institutional risk" | "uzman/uzmanlık/expert" yasağı **ve** "Onaylanmış istisna"nın sınırı — istisna metni tanıtım paragraflarını açıkça dışarıda bırakıyor | 21.08.2026 |
| 2 | `content/avukatlar.json` → Alper Örnek, Key Focus #1 | "gerektiğinde **uzman** vergi danışmanlığının koordinasyonu" | "coordination of **specialist** tax advice where required" | "specialist" yasağı; aynı şekilde istisna sınırı dışında | 21.08.2026 |
| 3 | `content/avukatlar.json` → B. Hüseyin Sayım, biyografi §2 | "**baş danışman** olarak görev almakta" | "acts as **leading counsel**" | "lider / öncü" üstünlük iddiası yasağı | 21.08.2026 |
| 4 | `content/avukatlar.json` → B. Hüseyin Sayım, Key Focus #3 | "Sınır ötesi ticari projelerin **yürütülmesi**" | "**Leading** cross-border commercial projects" | Aynı yasak. Burada sıfat değil ulaç (*yürütmek*) — risk daha düşük, tamlık için kaydedildi | 21.08.2026 |
| 5 | `content/avukatlar.json` → Berkay Koçak, biyografi §1 | "**Yerleşik deneyimi** … kapsamaktadır" | "His **established experience** includes…" | Deneyim vurgusu; "İzin verilen içerik" kapalı listesinde karşılığı yok | 21.08.2026 |
| 6 | `content/avukatlar.json` → B. Hüseyin Sayım, `academicTitle` | "MSc" | "MSc" | "İzin verilen içerik" **hukuk alanındaki** akademik unvana izin veriyor; bu derece Galatasaray Üniversitesi'nde **Finansal Ekonomi** alanındadır | 21.08.2026 |
| 8 | `content/faaliyet-alanlari.json` → 11. alan (Gayrimenkul ve İnşaat), `overview[1]` | "işlem, mevzuat ve uyuşmazlık alanlarındaki **deneyimimizi** birleştiriyoruz" | "We combine transactional, regulatory and contentious **experience**" | Deneyim vurgusu; "İzin verilen içerik" kapalı listesinde karşılığı yok. 5 numaralı sapmayla aynı sınıf | 24.08.2026 |
| 10 | `/ekibimiz` kartları + `/ekibimiz/[slug]` başlık bloğu (`messages/*.json` → `Team.titles.mediator`) | "Avukat · **Uzman Arabulucu** · Ortak" | "Attorney at Law · **Expert Mediator** · Partner" | "Onaylanmış istisna"nın 19.08.2026'daki sınırı terimi "Sicil Bilgileri" satırıyla kısıtlıyor ve **sayfa başlıklarını açıkça dışarıda bırakıyordu**. Terim şimdi başlık bloğunda ve sicil no + yıl artık hiç gösterilmiyor — unvan onu belgeleyen kayıt olmadan duruyor. Kullanıcı uyarıldıktan sonra bu şekilde talimat verdi | 24.08.2026 |
| 11 | `content/avukatlar.json` → Egemen Işık, biyografi §3 | "öne çıkan **uzmanlık** konuları hâline gelmiştir" | "two of his core areas of scholarly **expertise**" | "uzman/uzmanlık/expertise" yasağı; "Onaylanmış istisna" yalnızca "Uzman Arabulucu" unvan satırı içindir | 01.10.2026 |
| 12 | `content/avukatlar.json` → Egemen Işık, biyografi §5 | "**uzman** arabuluculuk eğitimleri" | "**specialist** mediation training" | "uzman/specialist" yasağı; istisna kapsamı dışında. Kişi "Uzman Arabulucu" unvanını **taşımıyor** | 01.10.2026 |
| 13 | `content/avukatlar.json` → Egemen Işık §1, Ertuğrul Doğan Erzengin §1 | "Marmara Üniversitesi … **Dr. Öğr. Üyesi** / **Araştırma Görevlisi** olarak görev yapmaktadır" | "Assistant Professor / Research Assistant … at Marmara University" | "Geçmiş veya mevcut kamu görevi" yasağı — devlet üniversitesi kadrosu. Akademik unvan (Dr./Ph.D.) izinli; görev yeri ve kadro ayrı mesele | 01.10.2026 |
| 14 | `content/avukatlar.json` → Ertuğrul Doğan Erzengin, biyografi §2 | "çok uluslu bir bankanın genel müdürlük hukuk departmanında hukuki **deneyim kazanmıştır**" | "gained legal experience in the head-office legal department of a multinational bank" | Geçmiş istihdam / kurumsal referans ve deneyim vurgusu; kapalı listede karşılığı yok. 5 ve 8 numaralı sapmalarla aynı sınıf | 01.10.2026 |
| 16 | `content/avukatlar.json` → Türkan İrem Yalçın, unvan satırı (`Team.titles.mediatorRegistered`) | "Avukat · **Uzman Arabulucu** · Of Counsel" | "Attorney at Law · **Expert Mediator** · Of Counsel" (müşteri docx'inde TR "Avukat · **Arabulucu** · Of Counsel"; 15.12.2026'da kullanıcı talimatıyla TR "Uzman Arabulucu" yapıldı) | "uzman" / "expert" yasağı. İlk durumda iki dil **uyuşmuyordu** (docx: TR "Arabulucu", EN "Expert Mediator"); kullanıcı TR'yi "Uzman Arabulucu" yaparak eşitledi — TR metin docx'ten **bilinçli sapar**. "Onaylanmış istisna" bu kişi için **alınmadı** (yalnızca Berkay Koçak ve Alper Örnek'in "mediator" etiketi için geçerli); bu yüzden mevcut `Team.titles.mediator` anahtarı kullanılmadı, ayrı `mediatorRegistered` etiketi açıldı | 15.12.2026 |
| 17 | `content/avukatlar.json` → Türkan İrem Yalçın, biyografi §2 | "Meram Elektrik Dağıtım A.Ş. (MEDAŞ) ve Enerjisa bünyesinde çalışmıştır. Enerjisa'nın regülasyon ve uyum ekibinde Başkent EDAŞ, AYEDAŞ ve Toroslar EDAŞ'a hukuki danışmanlık vermiştir" | "has held in-house roles at Meram Elektrik Dağıtım A.Ş. (MEDAŞ) and Enerjisa … advising Başkent EDAŞ, AYEDAŞ and Toroslar EDAŞ" | Geçmiş işverenler (geçmiş istihdam) **ve** hukuki danışmanlık verilen şirketlerin adları — müvekkil / referans listesi yasağı. 14 numaralı sapmadan daha açık: kurum adları verilmiş | 15.12.2026 |
| 18 | `content/avukatlar.json` → Türkan İrem Yalçın, biyografi §3 | "idari uyuşmazlıklarda ve EPDK … nezdindeki süreçlerde görev almıştır" | "**Her experience** also covers administrative disputes and proceedings before … (EMRA)" | Deneyim vurgusu; kapalı listede karşılığı yok. 5, 8 ve 14 numaralı sapmalarla aynı sınıf (TR metinde "deneyim" kelimesi yok, yalnızca EN'de) | 15.12.2026 |
| 19 | `content/avukatlar.json` → Türkan İrem Yalçın, biyografi §1 | "Elektrik Enerjisi Satış Sözleşmeleri başlıklı yüksek lisans tezi, 2022 yılında Yetkin Yayınları tarafından kitap olarak yayımlanmıştır" | "Her master’s thesis, Electricity Supply Agreements, was published as a book by Yetkin Yayınları in 2022" (EN'de yayınevi adı 15.12.2026'da kullanıcı talimatıyla "Yetkin Publishing" yerine Türkçe özel isim "Yetkin Yayınları" yapıldı; docx'teki Türkçe tez adı kullanıcı talimatıyla **EN metinden çıkarıldı**, İngilizce hali kaldı — docx'ten bilinçli sapma; TR metinde Türkçe tez adı durur) | Tez başlığı (TR'de), kitap, yayınevi ve yayın yılı; "İzin verilen içerik" kapalı listesinde karşılığı yok. Mevcut üç ortakta tez başlığı kullanıcı talimatıyla kaldırılmıştı (tutarsızlık, bkz. 15) | 15.12.2026 |
| 20 | `content/avukatlar.json` → Türkan İrem Yalçın, Key Focus #5 | "2022 yılından bu yana ticaret, iş, tüketici ve enerji hukuku alanlarında arabuluculuk" | "**Accredited** mediator in commercial, employment, consumer and energy disputes since 2022" | Yıl bilgisi ve arabuluculuk faaliyeti kapalı listede yok; "Accredited" ifadesinin TR metinde karşılığı **yok** (iki dil uyuşmuyor). 16 numaralı unvanla birlikte okunmalı | 15.12.2026 |
| 21 | `content/avukatlar.json` → Türkan İrem Yalçın, biyografi §2 | "**Mesleğe 2014 yılında başlayan** Türkan İrem" | "She **began practising law in 2014**" | Mesleğe başlama tarihi "İzin verilen içerik" listesinde **vardır**; ancak diğer üç kişide bu bilgi (sicil bölümüyle birlikte) kullanıcı talimatıyla **kaldırılmıştı**. Yasak değil, tutarsızlık. Müşteri metni olduğu için değiştirilmedi | 15.12.2026 |
| 22 | `content/avukatlar.json` → Egemen Işık, `titles` (unvan satırı) | "Avukat · Akademik Danışman · Of Counsel" | "Attorney at Law · Academic Advisor · Of Counsel" | "Avukat / Attorney at Law" **müşteri metninde yoktu**; kullanıcı talimatıyla eklendi. Kişi Marmara Üniversitesi'nde Dr. Öğr. Üyesi (bkz. 13) — baroya kayıtlı avukat olup olmadığı **teyit edilmedi**; yanlış beyan disiplin riski taşır. Baro kaydı doğrulanmadan yayında tutulması önerilmez. Geri alınırsa `titles` içinden `"attorney"` çıkarılır | 15.12.2026 |

**7 — Yapısal sapma.** "İzin verilen içerik" listesi kapalıdır ve içinde
**biyografi paragrafı** ile **Key Focus listesi** yoktur; her ikisi de
`/ekibimiz/[slug]` sayfalarında yayındadır (`intro`, `keyFocus`). Bu sınır ilk
olarak broşür turunda `intro` ile aşılmıştı; müşteri PDF'i bunu genişletti.
Alanlar "uzmanlık anlamına gelmemek kaydıyla … nötr bilgi" izniyle
savunulabilir, ancak 1–5 numaralı ifadeler bu savunmanın dışında kalır.
(21.08.2026)

Türkçe metinler **taslak çeviridir ve müşteri onayı beklemektedir** — 1–5 ve
8'de yasaklı ifade, birebir çeviri tercih edildiği için Türkçe metne de
girmiştir.

**9 — Yapısal sapma (Core Services).** Müşteri PDF'inin 13 faaliyet alanı,
alan başına 7–10 maddelik **Core Services** listesi içerir (toplam 122
madde) ve bunlar `/faaliyet-alanlari/[slug]` sayfalarında yayındadır.
"İzin verilen içerik" listesi kapalıdır ve içinde hizmet kataloğu yoktur;
alanlar "uzmanlık anlamına gelmemek kaydıyla … nötr bilgi" izniyle
savunulabilir. Metnin dili nötr ve bilgilendiricidir — üstünlük iddiası,
rakam, dava veya müvekkil örneği taraması **temiz** çıkmıştır. (24.08.2026)

15. alan **Enerji Hukuku ve Elektrik Piyasası Düzenlemeleri**'nin 10 maddelik
Core Services listesi de aynı yapısal sapma kapsamındadır; kaynağı müşterinin
`kaynak/icerik/KSO_Enerji_Hukuku_ve_Elektrik_Piyasasi_Duzenlemeleri_TR_EN.docx`
dosyasıdır (TR ve EN birebir). Aynı tarama bu metinde de **temiz** çıktı
("uzman", "lider", "deneyim", "başarı", rakam, dava/müvekkil örneği yok;
"müvekkil/clients" yalnızca nötr bir sözcük olarak geçiyor, EPDK ve EPİAŞ
düzenleyici kurumlardır). (15.12.2026)

**15 — Yapısal sapma (Of Counsel kayıtları).** Egemen Işık ve Ertuğrul
Doğan Erzengin `/ekibimiz` listesinin altında ayrı bir listede (ana gridle
aynı 3 kolonlu düzen; 15.12.2026'ya kadar ortalı 2'li satırdı) ve
`/ekibimiz/[slug]` sayfalarıyla yayındadır (`counsel: true`). Metinler
müşterinin `*_TR_EN_KSO_Terminology.docx` dosyalarından **birebir** alındı.
"İzin verilen içerik" kapalı listesinde şunların karşılığı yoktur:
**Of Counsel / Akademik Danışman** unvanı (Ertuğrul Doğan Erzengin'de
"Avukat / Attorney at Law" ibaresi **yok** — baroya kayıtlı avukat olup
olmadığı teyit edilmedi. **Egemen Işık'a 15.12.2026'da kullanıcı talimatıyla
"Avukat / Attorney at Law" eklendi**, bkz. 22. Üçüncü Of Counsel kaydı Türkan
İrem Yalçın'ın docx'inde "Avukat / Attorney at Law" unvanı **vardır**, bkz.
16–21. Unvan sırası Egemen ve Ertuğrul'da "Akademik Danışman · Of Counsel"
— kullanıcı talimatı), **eğitim yılları, tez ve kitap başlıkları, yayınevi,
yurt dışı araştırma, yayın aşamasındaki eser, arabuluculuk ve spor hukuku
eğitim sertifikaları**, "rigorous doctrinal analysis" / "kapsamlı akademik
değerlendirme" gibi nitelemeler. Mevcut üç kişide eğitim yılı ve tez
başlığı kullanıcı talimatıyla **kaldırılmıştı**; bu iki kayıtta yayındadır
(tutarsızlık). 11–14 numaralı satırlar bu kayıtların yasaklı ifadeleridir.
Geri alınırsa yalnızca `content/avukatlar.json` içindeki ilgili metin
düzeltilir veya kayıtlar silinir. Baro görüşü alınması önerilir. (01.10.2026)

**15 için ek (15.12.2026) — "Akademik Danışman".** Müşteri docx'lerindeki TR unvan
"Danışman Akademisyen" kullanıcı talimatıyla **"Akademik Danışman"** olarak
değiştirildi (unvan satırı etiketi `Team.titles.academicAdvisor` ve Egemen Işık /
Ertuğrul Doğan Erzengin biyografi §1). TR metin bu noktada müşteri docx'inden
bilinçli olarak sapar; EN "Academic Advisor" değişmedi.

**15 için ek (15.12.2026) — yayınevi adları.** EN biyografilerde yayınevi adları özel
isim oldukları için kullanıcı talimatıyla Türkçe haliyle yazıldı: "On İki Levha
Yayıncılık" (Egemen Işık, Ertuğrul Doğan Erzengin; docx'te "On İki Levha
Publishing") ve "Yetkin Yayınları" (Türkan İrem Yalçın; docx'te "Yetkin
Publishing"). EN metin bu noktada müşteri docx'inden bilinçli olarak sapar; TR
metin değişmedi.

**15 için ek (15.12.2026) — çalışma alanı etiketleri.** Bugünden itibaren Egemen
Işık, Ertuğrul Doğan Erzengin ve Türkan İrem Yalçın'ın `/ekibimiz` kartında da
ortaklardaki gibi 4 kısa çalışma alanı etiketi (`practiceLabels`) gösteriliyor.
Üç ortağın etiketleri müşteri PDF'inden gelir; bu üçünün etiketleri ise
kullanıcı talimatıyla kendi `keyFocus` başlıklarından **kısaltılarak türetildi,
müşteri metni değildir**. Etiketlerde "uzman" veya "deneyim" ifadesi yoktur
(taranmıştır). Etiketler düz metindir, alan sayfalarına link vermez. Geri
alınırsa yalnızca bu üç kaydın `practiceLabels` dizisi boşaltılır, kod
değişmez. Müşteri onayı ve baro görüşü önerilir.

---

### 📌 Müşteriye sorulacak — karşılıksız Key Focus alanları

`/ekibimiz/[slug]` sayfalarındaki Key Focus başlıklarından **ikisinin** 15'lik
faaliyet alanı listesinde karşılığı yok. Key Focus başlığı olarak yayında
kalıyorlar, ancak bir alan sayfasına link vermiyorlar:

| Key Focus | Kimde | Durum |
|---|---|---|
| Healthcare & Regulatory Law | Alper Örnek | "Regulatory" 7. alana düşüyor, **sağlık sektörü** (ruhsat, lisans, işletme uyumu) hiçbir alanda yok |
| Sustainability & Environmental Regulation | Alper Örnek | Karbon Hukuku, ETS, çevresel uyum — tamamen karşılıksız |

~~Business Immigration & Citizenship (Berkay Koçak)~~ — 25.08.2026'da eklenen
14. alan **Göçmenlik Hukuku / Immigration Law** (`content/faaliyet-alanlari.json`
→ `gocmenlik-hukuku`) bunu karşılıyor; Berkay'ın `practiceAreas` listesine
eklendi. Bu, kullanıcının doğrudan talimatıyla eklendi — 13/14 sorusuna
verilen bir cevap değil, yalnızca bu tek Key Focus için nokta çözüm.

~~Energy Law & Electricity Market Regulation (Türkan İrem Yalçın)~~ —
15.12.2026'da eklenen 15. alan **Enerji Hukuku ve Elektrik Piyasası
Düzenlemeleri / Energy Law and Electricity Market Regulation**
(`content/faaliyet-alanlari.json` → `enerji-hukuku-ve-elektrik-piyasasi-duzenlemeleri`)
bunu karşılıyor; Türkan İrem Yalçın'ın `practiceAreas` listesine eklendi.
Kaynak müşterinin `*_Enerji_Hukuku_…_TR_EN.docx` dosyası ve alan, kullanıcının
doğrudan talimatıyla eklendi; docx bu alan için yalnızca onu belirtiyor.
Türkan'ın diğer Key Focus başlıkları (Commercial Law, Competition, Data
Protection, Mediation) için `practiceAreas` bağlantısı **kurulmadı**.

Not: bu değişiklikten önce sitede `cevre-ve-karbon-hukuku` adlı bir alan
vardı ve müşteri PDF'i onu kapsamıyor; 13'lük listeye geçişte kalktı.

Müşteri kalan iki alan için "eklensin mi?" sorusuna cevap verene kadar yeni
alan **eklenmez**. (24.08.2026; 25.08.2026 ve 15.12.2026 güncellemeleri)

---

### Blog / makale bölümü

**Sorulmadan ekleme.** 2024 değişikliği sonrası tartışmalı. İstenirse rota
oluştur ama içerik üretme ve ana navigasyonda öne çıkarma. Yayına almadan
önce baro görüşü alınacaktır.

---

## SEO Düzeltmesi (08.09.2026)

Google, Türkçe sayfaları İngilizce metadata ile indekslemiş ve arama
sonuçlarında "Bu sayfanın çevirisini yap" gösteriyordu. Teşhis canlı
`www.kso.av.tr` üzerinde curl ile doğrulandı: `defaultLocale:"en"` +
`localePrefix:"as-needed"` nedeniyle `www.kso.av.tr/faaliyet-alanlari`
ve `/kariyer` gibi önek'siz Türkçe-slug URL'ler gerçekten canlı ve
`/practice-areas`/`/careers`'a next-intl middleware'i tarafından
**307 Temporary Redirect** ile yönleniyordu — 307 kalıcı olmadığı için
Google eski Türkçe-slug URL'yi indekste tutup arkasındaki İngilizce
içeriği gösteriyordu. Ayrıca hiçbir sayfada `<link rel="canonical">`
yoktu (hreflang zaten next-intl'in otomatik `Link` HTTP header'ıyla her
sayfada mevcuttu — bu eksik değildi).

Yapılan değişiklikler:
- `src/middleware.ts`: next-intl'in ürettiği 307'ler 308'e yükseltilir
  (`localeDetection:false` olduğu için bu middleware'deki her redirect
  yapısaldır, gerçekten kalıcıdır — next-intl'in kendisi bunu
  yapılandırılabilir kılmıyor, bu yüzden middleware sarmalandı).
- `src/lib/site.ts`: `siteUrl` → `https://www.kso.av.tr` (apex
  `kso.av.tr`'nin buraya 308 ile yönlendiğini canlıda curl ile
  doğruladıktan sonra — ters yönlendirme yok).
- `src/lib/seo.ts` (yeni): `buildAlternates()` (canonical + tr/en/
  x-default hreflang, `<head>` içine — HTTP header'a ek, çelişmez) ve
  `buildPageTitle()`/`buildPageMetadata()` (bkz. "Marka adı yazımı" →
  "'|' kaldırıldı" notu). `sitemap.ts` da aynı modülü kullanır,
  `alternates.languages`'a `x-default` eklendi.
- `src/components/OrganizationJsonLd.tsx` (yeni): Organization +
  LocalBusiness JSON-LD, root layout'ta sitewide render edilir.
  Yalnızca nesnel alanlar — ad, adres, telefon, e-posta, url, logo
  (`public/logo.svg`; raster logo yok, icat edilmedi), `sameAs`
  (`content/buro.json` → `office.linkedin`). Puan, yorum, "en iyi/
  lider/uzman" ifadesi veya pazarlama açıklaması **yok** (madde 7
  kısıtı, bu dosyanın en üstündeki yasak listesiyle aynı).

Geri alınırsa: `src/middleware.ts`'teki 308 sarmalaması kaldırılır,
`src/lib/site.ts` `kso.av.tr`'ye döner, `src/lib/seo.ts` ve
`OrganizationJsonLd.tsx` silinir, sayfaların `generateMetadata`'sı
`buildPageMetadata` çağrısından önceki düz `{title, description}`
biçimine döner.

---

## 🎨 TASARIM YÖNÜ

### Motto: "Simple is the best"

Sade, abartısız, şık. Az eleman, bol boşluk, güçlü tipografi. Görsel efekt
değil, hiyerarşi ve ritim ile ciddiyet kur.

### Referans: esin.av.tr

Ton referansı olarak Esin Avukatlık Ortaklığı sitesi alınmıştır — **birebir
kopya değil.** Alınacak yaklaşım:
- Ana sayfa neredeyse boş: tek görsel/başlık + üç yönlendirme + iletişim
- Yatay üst navigasyon, sayfa sayısı az
- Kurumsal, soğuk, dingin renk paleti
- İçerik ön planda, dekorasyon arka planda

### ⛔ Görsel olarak YASAK

Bunlar bu projede kesinlikle kullanılmayacak — önerme bile:

- Glassmorphism, neumorphism, brutalism, claymorphism
- Gradient arka plan, gradient metin, blur/backdrop-filter efektleri
- Parallax, scroll-triggered animasyon, sayı sayaçları, typewriter efekti
- Otomatik geçen carousel/slider, video arka plan
- Emoji, ikon kalabalığı, dekoratif illüstrasyon
- Neon/canlı renkler, koyu tema varyantı
- Hover'da büyüyen kartlar, 3D transform, tilt efekti

**İSTİSNA:** Hero üst kenarında, navy header ile fotoğrafı kaynaştırmak
amacıyla tek renkli (primary → transparent) dikey gradient maske
kullanılabilir. Bu dekoratif değil, iki bloğu birleştiren yapısal bir
maskedir. Renkli/çok duraklı gradient, gradient metin ve diğer dekoratif
gradient kullanımları YASAK olmaya devam eder.

### ✅ İzin verilen hareket

- 150–200ms opacity/transform geçişleri (link, buton hover)
- `prefers-reduced-motion` her zaman desteklenir
- Statik, tek seferlik fade-in kabul edilebilir ama zorunlu değil

### Tasarım sistemi kuralları

- Renk paleti `kaynak/` içindeki kurumsal renk kodlarından türetilir.
  Uydurma renk kullanma. (bkz. "Renk kararı")
- **Tek font ailesi** kullanılır (bkz. "Tipografi kararı"), `font-display: swap`
- Tüm renk, spacing, tipografi değerleri `globals.css` içinde `@theme`
  bloğunda **CSS değişkeni** olarak tanımlanır. Component içinde ham hex,
  ham px **yazma**.
- Spacing ölçeği 4px tabanlı, tutarlı kullanılır

### Renk kararı

Kimlik **tek renk** üzerine kuruludur. Kaynak dosyalardan doğrulanmıştır.

- **Ana renk:** `#1F2A44` (Sodalite Blue) — 8 SVG ve 5 PDF'te teyitli
- **Zemin:** `#F7F8FA` — aynı kaynaklarda teyitli
- **Gri skalası** broşürlerden çıkan navy-tonlu grilerden türetilir:
  `#30353D`, `#566078`, `#737B88`, `#9298A1`, `#D4D6D9`. Ara basamaklar
  bunlardan interpolasyonla üretilir, `docs/design-system.md`'de
  "türetilmiş" olarak işaretlidir.
- **Ayrı vurgu rengi YOKTUR.** Vurgu şu dört araçla kurulur:
  ton farkı, font ağırlığı, boşluk, navy zeminli bloklar.
  Yeni bir vurgu rengi ekleme — sorman gereken bir durumsa sor.

#### Kontrast kuralları (ihlal edilemez)

- ⛔ `#D4D6D9` **açık zeminde kullanılmaz** — `#F7F8FA` üzerinde 1.37:1.
  Metin, ikon, kenarlık, ayraç, focus ring: hiçbiri. **Yalnızca navy
  zeminde** kullanılır (orada 9.79:1).
- ⛔ `#737B88` **gövde metni değildir** — `#F7F8FA` üzerinde 4.02:1.
  Yalnızca **≥24px başlık**, ikon ve kenarlık olarak kullanılır.
  Yardımcı metin, dipnot, form helper text, placeholder olarak **yasak**.
- ⛔ `#9298A1` **metin ve UI sınırı olarak kullanılmaz** — 2.73:1.
  Açık zeminde yalnızca anlam taşımayan dekorasyon.

Tam token tablosu, her tokenin kontrast oranı ve izinli/yasaklı kullanımı:
`docs/design-system.md` — UI kararlarında tek referans budur.

### Layout kararları

- **Hero:** ofis/şehir fotoğrafı, üstünde başlık. Fotoğraf üzerindeki
  metin için `#1F2A44` overlay **zorunludur** — opaklık ve gerekçesi
  `docs/design-system.md` "Hero overlay kuralı" bölümünde.
- **Ekip:** fotoğraflı 3'lü grid. Kart içeriği CLAUDE.md'nin "İzin
  verilen içerik" listesiyle sınırlıdır.
- **Navigasyon:** yatay üst nav, sağda dil değiştirici, mobilde
  hamburger. Nav'da CTA butonu **yok** (TBB yasağı).
- **Dil:** Türkçe varsayılan + İngilizce.

### Tipografi kararı

- **Tek font ailesi: EB Garamond** — hem başlık hem gövde. İkinci aile
  eklenmez.
- Gövde: **17px** taban, `line-height` **1.6**, satır uzunluğu
  **65–70 karakter**
- Ağırlıklar: başlık **500/600**, gövde **400**
- `next/font` ile **self-host**; subset olarak **`latin` ve `latin-ext`**
  yüklenir (Türkçe ğĞşŞıİ için `latin-ext` zorunludur)

### Marka adı yazımı

Site genelinde **tek biçim**: `Koçak | Sayım | Örnek` — dikey çizgi
ayıraçla, kurumsal logodaki biçimle birebir. Orta nokta (`·`) veya başka
bir ayıraç kullanılmaz.

Tek kaynak `messages/*.json` içindeki `Brand.name`'dir; footer telif satırı
ve logo `alt` metni oradan okur. `Metadata.title` de aynı biçimdedir;
`titleTemplate` ayıracı **tire**dir ki dikey çizgilerle karışmasın:

```
Ekip — Koçak | Sayım | Örnek
```

Avukat adı iki parçalıdır. **Akademik unvan adın YANINDA**, virgülle;
**mesleki unvanlar adın ALTINDA**, orta noktayla ayrılmış sırada:

```
Berkay Koçak, LL.M.                 Berkay Koçak, LL.M.
Avukat · Uzman Arabulucu · Ortak    Attorney at Law · Expert Mediator · Partner

Berhudan Hüseyin Sayım, MSc         Berhudan Hüseyin Sayım, MSc
Avukat · Ortak                      Attorney at Law · Partner
```

Kurallar:

- `Avukat` / `Attorney at Law` ibaresi **düşürülmez**; "İzin verilen
  içerik" listesinde yer alan mesleki unvandır. EN yazım **tiresizdir**
  (24.08.2026 kullanıcı kararı; önceki biçim `Attorney-at-Law` idi).
- Akademik unvan kısaltmaları: `LL.M.` ve `MSc`. `MsC`, `M.Sc.`, `M.A.`
  **kullanılmaz.**
- Ad + derece yalnızca **başlık** konumlarında birleştirilir: `/ekibimiz`
  kart başlığı ve `/ekibimiz/[slug]` `h1`. `<title>` metadata, portre `alt`
  metni ve faaliyet alanı çapraz linkleri **düz adı** kullanır.
- Unvan sırası veridedir (`content/avukatlar.json` → `titles`), etiket
  metinleri `messages/*.json` → `Team.titles` altındadır. Ad + derece
  kalıbı `Team.nameWithDegree`, iki dilde de `{name}, {degree}`.

Biçim `src/lib/content.ts` içindeki `titleLine()` ve `displayName()`
fonksiyonlarında tektir.

#### ⚠️ İstisna: `<title>` / `og:title` — "|" kaldırıldı (08.09.2026)

Yukarıdaki "tek biçim" kuralı `Brand.name`'in (`"Koçak | Sayım | Örnek"`,
dikey çizgili) logo `alt` metni ve footer telif satırında **değişmeden
kaldığını** söyler — bu hâlâ geçerli. Ancak `<title>` ve `og:title`
metinleri (yalnızca bunlar) 08.09.2026'da SEO düzeltmesi kapsamında
**pipe'sız hâle getirildi**: Google, "|" ayıracını görüp başlığı kendi
başına yeniden yazıyordu (arama sonuçlarında "bu sayfanın çevirisini
yap" uyarısıyla birlikte gözlemlendi). `messages/*.json` →
`Metadata.title` artık `"Koçak Sayım Örnek Hukuk Bürosu"` /
`"Koçak Sayım Örnek Law Firm"` (önceki: `"Koçak | Sayım | Örnek —
Hukuk Bürosu"`); `Metadata.titleTemplate` kaldırıldı, yerine
`Metadata.titleSuffix` (`"Koçak Sayım Örnek"`, pipe'sız) geldi. Her
sayfa artık `src/lib/seo.ts` → `buildPageMetadata()`/`buildPageTitle()`
ile kendi mutlak başlığını üretir: sayfa adı 40 karakteri aşarsa sonek
hiç eklenmez (`40 + " - Koçak Sayım Örnek" = 60`, üst sınır garantili).
Geri alınırsa yalnızca `messages/*.json` → `Metadata.title`/
`titleSuffix` ve `src/lib/seo.ts` değişir; `Brand.name` etkilenmez.

**01.10.2026 — EN marka adı alanları pipe kullanmıyor (önceki sapma
notu GEÇERSİZ).** Aynı gün önce İngilizce ana sayfa başlığı için
`"Koçak | Sayım | Örnek Attorneys at Law"` (pipe'lı) bilinçli bir sapma
olarak eklenmişti; **bu sapma artık geçerli değil, kaldırıldı.**
Güncel durum: EN `Metadata.title` ve `Metadata.homeTitle`
(`messages/en.json`) ikisi de `"Koçak Sayım Örnek Attorneys at Law"`;
bunlardan beslenen `<title>`, `og:title`, `og:site_name` ve JSON-LD
`name` pipe içermez. JSON-LD `alternateName` = `["Koçak Sayım Örnek",
"KSO"]` (pipe'sız, locale'e bağlı değil). Sebep: Google'ın "|"
karakterini ayırıcı sanıp başlığı yeniden yazması. Türkçe
(`Metadata.title`/`homeTitle` = `"Koçak Sayım Örnek Hukuk Bürosu"`) ve alt
sayfa title formatı (`titleSuffix`) değişmedi. `Brand.name`
(`Koçak | Sayım | Örnek`, logo/footer — görsel marka yazımı) ve
`description`/`metaDescription`/`content/` metinleri pipe'lı kalır; bunlar
title etiketi değildir.

**01.10.2026 — noindex.** `/gizlilik-politikasi` ve `/yasal-uyari` (tr +
en) `robots: { index: false, follow: true }` taşır (`buildPageMetadata`
→ `robots` parametresi). İkisi `sitemap.ts`'te yoktur (noindex sayfayı
sitemap'te tutmak çelişkili sinyaldir) ve `robots.ts`'te Disallow
edilmez — Googlebot noindex'i görebilmek için sayfayı tarayabilmelidir.
Canonical/hreflang ve footer linkleri kalır.

#### ⚠️ İstisna: Ana sayfa hero başlığı — KALDIRILDI (05.09.2026)

`Home.heroTitle` ("Welcome to Our Law Firm" / "Hukuk Büromuza Hoş
Geldiniz") kullanıcı talimatıyla tamamen kaldırıldı; anahtar
`messages/*.json`'dan silindi. Hero `<h1>` artık `heroSubtitle.lead`
metnini taşıyor (bkz. "Görsel Değişiklikler Günlüğü" veya
`src/app/[locale]/page.tsx`), ikinci cümle (`heroSubtitle.body`)
altında normal boyutta duruyor.

Bu bölüm daha önce hero başlığında marka adının `KOÇAK|SAYIM|ÖRNEK`
biçiminde (büyük harf, boşluksuz) göründüğünü ve "tek biçim" kuralından
kasıtlı saptığını kaydediyordu (24.08.2026). O metin artık sitede yok;
`Brand.name` (`Koçak | Sayım | Örnek`) diğer tüm konumlarda —footer
telif satırı, logo `alt` metni, `Metadata.title`— değişmeden geçerli
olmaya devam ediyor. Geri alınırsa yalnızca `Home.heroSubtitle.lead`
metni "Welcome to Our Law Firm" / "Hukuk Büromuza Hoş Geldiniz" olarak
değiştirilip ayrı bir `h1` satırına taşınır; kodun geri kalanı durur.

#### ⚠️ İstisna: Kariyer sayfası gövde metninde kalın ifadeler

"Tipografi kararı" bölümü gövde metninde 500/600 ağırlık **kullanılmaz**
der. `/kariyer` sayfasında bu kuraldan **bilerek sapılır**: kullanıcının
25.08.2026 talimatı hangi ifadelerin kalın kalacağını kelime kelime
belirtti (TR: "özgeçmişlerini", "İngilizce yeterliliklerine ilişkin
bilgileri", "kısa bir motivasyon mektubunu"; EN: "CV", "English
proficiency", "motivation letter").

En küçük sapma için başlıklarda zaten kullanılan `font-medium` (500)
ağırlığı uygulanır — yeni bir ağırlık basamağı eklenmedi. Kaynak metin
`content/kariyer.json` içinde `**...**` ile işaretlidir;
`src/app/[locale]/kariyer/page.tsx` → `parseParagraph()` bunu `<strong
className="font-medium">` olarak render eder. Aynı fonksiyon paragraf
içinde geçen `office.email` (`info@kso.av.tr`) metnini otomatik mailto
linkine çevirir — ayrı bir e-posta paragrafı yoktur.

Kapsam yalnızca bu sayfadaki bu üç ifadedir. Geri alınırsa
`content/kariyer.json` içindeki `**` işaretleri kaldırılır, kod
değişmez.

---

## 🧰 SKILL KULLANIMI

### ui-ux-pro-max

Skill proje kökünde değil, **kullanıcı seviyesinde** kurulu:
`~/.claude/skills/ui-ux-pro-max/`. Göreli `.claude/skills/...` yolu bu
projede **çalışmaz** — proje kökünde `.claude/` dizini yoktur.

**Öncelikli çağırma yöntemi:** Skill aracıyla doğrudan `ui-ux-pro-max`
adıyla çağır.

CLI gerekirse mutlak yol kullanılır:
`C:/Users/vbari/.claude/skills/ui-ux-pro-max/scripts/search.py`

Tasarım kararı vermeden önce bu skill'e danış. Ancak **çıktısını filtrele** —
skill'in veritabanı trend efektlere (glassmorphism, gradient, animasyon)
ağırlık verir; yukarıdaki yasak listesine takılan hiçbir öneriyi uygulama.

Kullanılacak arama yönü:

```bash
python3 "C:/Users/vbari/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "law firm corporate minimal editorial serif restrained" \
  --design-system -f markdown -p "Hukuk Burosu"

python3 "C:/Users/vbari/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "typography serif pairing professional" 
python3 "C:/Users/vbari/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "whitespace spacing scale editorial"
python3 "C:/Users/vbari/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "accessibility contrast focus keyboard" --domain ux
python3 "C:/Users/vbari/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "layout responsive" --stack nextjs
python3 "C:/Users/vbari/.claude/skills/ui-ux-pro-max/scripts/search.py" \
  "layout responsive" --stack html-tailwind
```

`nextjs-tailwind` diye bir stack **yoktur** — skill hata verir. Next.js ve
Tailwind kuralları iki ayrı sorgu ile alınır.

Sentezlenen sonuç `docs/design-system.md` dosyasına yazılır ve sonraki tüm
UI kararlarında tek referans budur.

### Diğer skill'ler

Bir görev için uygun skill varsa kullan. Kullandığın skill'i ve neden
seçtiğini kısaca belirt.

### Skill önceliği

1. **ui-ux-pro-max** — tasarım sistemi, palet, tipografi, UX kuralları
2. **frontend-design** — component implementasyonu, styling kararları
3. **design-system** — token yapısı ve tutarlılık denetimi

**Kullanılmayacaklar:** banner-design, slides, brand

Bir skill'in önerisi CLAUDE.md'deki "Görsel olarak YASAK" listesiyle
çelişirse **CLAUDE.md kazanır.**

---

## 📁 Kaynak Dosyalar

Dizinin adı `kaynak/` — **alt çizgisiz.**

```
kaynak/
├── Kurumsal Logo/         Kurumsal logo (SVG)
├── Ortaklar Broşür/       3 avukatın broşürleri — kişi bilgileri buradan çekilir
├── Resimler/              Avukat portreleri
├── hero/                  Hero fotoğrafı
├── Kartvizit Görselleri/  Renk kodu ve tipografi referansı
├── Kurumsal Renkler/      Kurumsal renk kodları
└── icerik/                Müşterinin gönderdiği içerik dosyaları
```

`kaynak/` build'e dahil edilmez. `.gitignore`'a **ekleme** — repoda kalsın,
sadece `public/` altına kopyalanmasın.

### Broşürden bilgi çıkarma kuralı

Broşürler farklı bir mecradır ve kuralları farklıdır. Broşürde bulunan
her bilgi siteye konulamaz.

1. Yalnızca "İzin verilen içerik" listesindeki alanları çıkar
2. Yasak kapsamına giren bir bilgiye rastlarsan **alma ve ayrıca rapor et**
3. Çıktı `content/avukatlar.json` dosyasına yazılır
4. Emin olmadığın bir alan varsa sor, tahmin etme

---

## Sayfa Yapısı

```
/                         Ana sayfa — sade, tek ekran, üç yönlendirme
/biz-kimiz                Büro tanıtımı
/ekibimiz                 3 avukat kartı + altında 3 Of Counsel kartı, aynı 3 kolonlu grid (izin verilen alanlarla sınırlı; bkz. sapma 11–22)
/ekibimiz/[slug]          Avukat detay
/faaliyet-alanlari        Alan listesi
/faaliyet-alanlari/[slug] Alan detayı — nötr, bilgilendirici dil
/kariyer                  Başvuru bilgisi — düz metin, form yok
/iletisim                 Adres, telefon, faks, e-posta, KEP, harita
/gizlilik-politikasi      Gizlilik ve kişisel verilerin korunması metni
/yasal-uyari              Yasal uyarı metni
```

`/kvkk` ve `/cerez-politikasi` **25.08.2026'da kullanıcı talimatıyla
kaldırıldı** (bkz. "KVKK / Mevzuat Gereklilikleri" bölümündeki not);
footer'daki tek linkleri de bu adımda kaldırıldı. `/iletisim`'deki
iletişim formu da aynı adımda tamamen kaldırıldı, harita ise gerçek bir
Google Maps embed'i (API anahtarsız) oldu.

"Kariyer" sayfası **24.08.2026'da kullanıcı talimatıyla eklendi**
(bkz. `/kariyer`) — önceki kayıt bu sayfanın gereksiz olduğunu
söylüyordu, kullanıcı kararı bunu tersine çevirdi. "Kurumsal
Sorumluluk" sayfası **hâlâ yok** — 3 kişilik büro için gereksiz.

**`/gizlilik-politikasi` ve `/yasal-uyari` 05.09.2026'da kullanıcı
talimatıyla eklendi.** Bunlar yukarıda kaldırılan `/kvkk` /
`/cerez-politikasi` sayfalarının geri getirilmesi DEĞİLDİR — o ikisi
hâlâ yok. Bu iki yeni sayfanın metni müşterinin
`kaynak/icerik/Gizlilik.docx` ve `kaynak/icerik/Yasal Uyarı.docx`
dosyalarından **birebir** alınmıştır (kısaltılmadı, değiştirilmedi;
içerik `content/gizlilik.json` ve `content/yasal-uyari.json`'da durur,
her ikisinin `_note` alanı kaynağı belirtir). Footer'a bu iki sayfaya
link veren ikinci bir sütun ("Legal" / "Yasal" başlığıyla, mevcut
"Contact" sütununun sağında) eklendi; link metinleri sayfa
başlıklarıyla birebir aynıdır (`messages/*.json` → `PrivacyPolicy.title`
/ `LegalNotice.title`). Geri alınırsa `src/app/[locale]/gizlilik-politikasi/`,
`src/app/[locale]/yasal-uyari/`, ilgili `content/*.json` dosyaları ve
`routing.ts`'teki iki `pathnames` girdisi kaldırılır; Footer'daki ikinci
sütun ve `messages/*.json` → `PrivacyPolicy`/`LegalNotice` anahtarları
silinir.

**⚠️ Başlık büyük/küçük harf düzeltmesi (05.09.2026, aynı gün).** Sayfa
başlıkları ilk sürümde docx'teki gibi TAMAMI BÜYÜK HARFLE eklenmişti
("YASAL UYARI", "GİZLİLİK VE KİŞİSEL VERİLERİN KORUNMASI" / EN "LEGAL
NOTICE", "PRIVACY NOTICE") — kaynak Word dosyasında bu başlıkların
gerçek karakterleri (bir `w:caps` biçim bayrağı değil) büyük harfle
yazılıydı. Kullanıcı bunun sitenin geri kalanındaki normal başlık
büyük/küçük harf kuralıyla ("Who We Are", "Contact" vb.) çeliştiğini
fark edip **normal yazıma çevrilmesini** istedi. Güncel değerler
"Yasal Uyarı" / "Gizlilik ve Kişisel Verilerin Korunması" (EN "Legal
Notice" / "Privacy Notice") — `messages/*.json` →
`PrivacyPolicy.title` / `LegalNotice.title`. Footer linkleri aynı
anahtarı okuduğu için otomatik olarak senkron kaldı, ayrı bir
düzeltme gerekmedi. Metin gövdesi (`content/gizlilik.json`,
`content/yasal-uyari.json`) bu değişiklikten etkilenmedi — yalnızca
başlık.

---

## KVKK / Mevzuat Gereklilikleri

> ⚠️ **25.08.2026 güncellemesi.** Bu bölümdeki maddelerin çoğu bir iletişim
> formunun ve `/kvkk` + `/cerez-politikasi` sayfalarının VARLIĞINI varsayıyordu.
> Kullanıcı 25.08.2026'da ikisini de açıkça kaldırılmasını talimatlandırdı
> (iletişim formu hiçbir zaman çalışmıyordu; `/kvkk` ve `/cerez-politikasi`
> tamamen silindi, bkz. bu dosyanın üst kısmındaki sayfa yapısı). Aşağıdaki
> maddeler bu nedenle **artık geçerli değil** ama KVKK'nın site geneli için
> (form olmasa da) bir aydınlatma metni/çerez bildirimi gerektirip
> gerektirmediği hukuki bir sorudur — **baro/hukuk görüşü alınması
> önerilir.** Geri alınırsa yalnızca ilgili sayfa dosyaları ve
> `messages/*.json`'daki çeviriler geri eklenir, bu not silinir.

- ~~`/kvkk` Aydınlatma Metni ve `/cerez-politikasi` sayfaları her build'de bulunur~~
- ~~İletişim formunda **ön işaretli olmayan** açık rıza checkbox'ı; onaysız submit engellenir~~ — form yok
- Çerez banner'ı kategori bazlı; "Reddet" gerçekten çalışır ve zorunlu olmayan
  çerezleri yüklemez (henüz kurulmadı — bu madde ileride banner eklenirse geçerli)
- Analytics gerekirse Plausible veya self-hosted Matomo. Google Analytics ekleme
- ~~Form spam koruması: honeypot + rate limit. reCAPTCHA yerine Cloudflare Turnstile~~ — form yok
- ~~İletişim formu minimum veri toplar: ad, e-posta/telefon, kısa konu.
  Dosya yükleme veya olay anlatımı alanı **ekleme**~~ — form yok; `/iletisim`
  artık yalnızca büro bilgileri ve harita içerir (bkz. sayfa yapısı listesi)

---

## Kod Konvansiyonları

- TypeScript strict mode; `any` kullanma
- Server Component varsayılan; `"use client"` sadece gerçekten gerekiyorsa
- İçerik `content/` altında MDX veya JSON — component içine hardcode etme.
  Mevcut dosyalar: `avukatlar.json` (avukat verisi), `faaliyet-alanlari.json`
  (alan listesi ve detayları), `buro.json` (hakkımızda paragrafları + büro
  iletişim bilgileri). Metin değerleri `{ tr, en }` biçiminde iki dilli
  tutulur ki müşteri iki dili yan yana görüp tek dosyadan düzeltebilsin.
  Boş string = veri yok; uydurulmaz ve ilgili satır/bölüm render **edilmez**
- Tailwind utility class; ayrı CSS dosyası açma
- i18n: `next-intl`, çeviriler `messages/tr.json` ve `messages/en.json`
- Görseller `next/image` ile; tüm görsellerde anlamlı `alt`
- Harici JS kütüphanesi eklemeden önce sor — bağımlılık sayısını düşük tut

## Erişilebilirlik ve Performans

- WCAG 2.1 AA: kontrast ≥ 4.5:1, tam klavye navigasyonu, görünür focus ring
- Semantik HTML: `<nav>`, `<main>`, `<article>`, doğru heading hiyerarşisi
- LCP < 2.5s, CLS < 0.1

## Komutlar

```bash
npm run dev
npm run build      # commit öncesi çalıştır
npm run lint
npm run typecheck
```

---

## Çalışma Kuralları

1. **Önce tasarım, sonra içerik.** Tasarım onaylanmadan gerçek metin/veri ekleme.
   Bu aşamada lorem ipsum ve gri placeholder box kullan.
2. **Kod yazmadan önce plan sun, onay bekle.** Plan mode varsayılan çalışma şeklidir.
3. **Karar noktalarında sor, varsayma.** Renk, tipografi, hero yaklaşımı, kart
   düzeni, dil desteği gibi konularda seçenekleri sun ve bekle. Tek başına
   estetik karar verme.
4. İçerik metni üretirken yasak kelime listesini her seferinde kontrol et.
5. Bir bölüm eklemek yönetmelik açısından şüpheliyse **ekleme ve sor.**
6. `npm run build` ve `npm run typecheck` geçmeden commit önerme.
7. Her onaylanan adımdan sonra commit at.
