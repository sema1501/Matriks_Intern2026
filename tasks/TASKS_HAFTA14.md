# 14. Hafta Görevleri — İşlem Komisyonu, Limit Emirleri, DCA Botu

**Bağlam:** Bu haftanın görevleri, benzer platformlarla (Binance, TradingView paper trading, Pionex,
3Commas, Cryptohopper, CoinStats) yapılan karşılaştırmadan çıktı. Üç görev de sanal alım-satım tarafını
gerçek bir borsaya yaklaştırıyor. Bugün:
- Her işlem **komisyonsuz** yapılıyor. Bu yüzden portföy, liderlik tablosu ve backtest sonuçları olduğundan iyi görünüyor.
- Yalnızca **anlık (piyasa) emri** var. "BTC 60.000$'a düşünce al" denemiyor.
- Bot yalnızca sinyalle (RSI / EMA) alım yapabiliyor. Piyasadaki en yaygın bot türü olan **DCA**
  (düzenli aralıklarla sabit tutarda alım) yok.

| # | Görev | Zorluk |
|---|-------|--------|
| 1 | İşlem komisyonu (portföy + bot + backtest) | Normal |
| 2 | Limit emirleri + piyasa fiyatının sunucuda belirlenmesi | **Zor** |
| 3 | DCA botu (canlı + backtest) | Normal |

**Önerilen sıra: 1 → 2 → 3.** Üç görev de `PortfolioService.BuyAsync` / `SellAsync` üzerinden işlem
yapıyor. Komisyon oraya bir kez doğru eklenirse limit emri ve DCA botu onu kendiliğinden kullanır.
Ters sırada yapılırsa komisyon üç ayrı yerde elle eklenmek zorunda kalır.

> **13. haftayla ilişki:** #105 (Docker), #107 (HttpOnly cookie) ve #109 (navbar) `main`'e birleşti;
> başlamadan önce `git pull` ile güncel `main`'i al. **#106 (backtest metrikleri) henüz birleşmedi.**
> Görev 1'in ve Görev 3'ün backtest kısımları, #106'nın değiştirdiği `BacktestService` / `BacktestDtos`'a
> dokunuyor: **#106 birleşmeden backtest kısımlarına başlama** (diğer kısımlarla başlayabilirsin).

> **Numaralandırma ve süreç:** Her görev için önce bir **GitHub Issue** aç; branch `feature/<issue-no>-kisa-ad`,
> commit ve PR başlıkları `#<issue-no> ...`. Kod içine `// Görev NN` yazma. **Her görev ayrı branch ve
> ayrı PR olacak.**

---

## 1. İşlem Komisyonu

**Bu görev ne işe yarıyor?**

Gerçek borsalar her alım ve satımda küçük bir ücret keser (Binance spot: %0,1). Bizde bu ücret yok. Sonuç
olarak günde 50 kez al-sat yapan bir bot, gerçekte zarar edecekken bizde kârlı görünebiliyor. Backtest
sonuçları da aynı nedenle gerçekçi değil. Bu görev, uygulamadaki **tüm** sanal işlemlere ayarlanabilir
bir komisyon ekliyor.

*Basit benzetme:* Döviz bürosunda bozdurduğun her para için küçük bir masraf ödersin. Çok sık bozdurursan
masraf kârını yer. Uygulama bunu şu an hiç hesaba katmıyor.

**Önce oku:** `Services/PortfolioService.cs` (`BuyAsync`, `SellAsync`, `GetLeaderboardAsync`),
`Models/Transaction.cs`, `DTOs/PortfolioDtos.cs`, `Services/BotAutoTradeExecutor.cs`,
`Services/BacktestService.cs` (`Simulate`, `SimulateEma`), `Services/TransactionCsvWriter.cs` ve
`TransactionXlsxWriter`, `frontend/src/components/TradeForm/TradeForm.jsx`.

**Yapılacaklar**
- `appsettings.json`'a `Trading:CommissionRate` ayarı (varsayılan `0.001` = %0,1). `PortfolioSnapshotOptions`
  ve `TradingBotOptions` nasıl okunuyorsa (`SectionName` + `Program.cs`'te `Configure<>`) aynı deseni kullan. Oran negatif ya da
  %5'ten büyükse uygulama açılışta hata versin.
- `Transaction` modeline `Fee` alanı (USD cinsinden). Migration'da eski kayıtlar `0` olsun.
- **Komisyon tek yerde hesaplansın:** `PortfolioService.BuyAsync` / `SellAsync` içinde.
  - **Alım:** kullanıcıdan `adet × fiyat + komisyon` düşülür. Bakiye kontrolü komisyonu da kapsamalı.
    Bakiyesi tam `adet × fiyat` kadar olan kullanıcı "Yetersiz bakiye" almalı.
  - **Satım:** kullanıcıya `adet × fiyat − komisyon` eklenir.
  - **Ortalama maliyet** (`AvgBuyPrice`) alım komisyonunu da içersin. Böylece kâr/zarar komisyonu
    hesaba katar. Bu kararı ve nedenini kodda kısa bir yorumla yaz.
- Bot işlemleri (`BotAutoTradeExecutor`) `PortfolioService` üzerinden geçtiği için ekstra kod gerekmemeli.
  Bunu bir testle doğrula.
- `TransactionDto`, işlem geçmişi tablosu ve CSV / Excel dışa aktarma: yeni **Komisyon** sütunu (TR/EN başlık).
- **Backtest** (#106 birleştikten sonra): simülasyondaki her alım ve satıma aynı oran uygulansın.
  Özete toplam ödenen komisyon eklensin (`BacktestSummaryDto.TotalFees`).
- Frontend `TradeForm.jsx`: tutarın altında "Komisyon (%0,1): $X" ve "Toplam: $Y" satırları.
  Oran sabit yazılmasın, backend'den alınsın. Bunun için küçük bir uç ekle, örn.
  `GET /api/Portfolio/trading-config`.

**Kabul kriterleri**
- [ ] 1 BTC × 60.000$ alımda bakiyeden 60.060$ düşüyor (oran %0,1), işlem geçmişinde komisyon 60$ görünüyor
- [ ] Bakiyesi tam 60.000$ olan kullanıcı aynı alımı yapamıyor, anlaşılır bir hata alıyor
- [ ] Aynı fiyattan al-sat yapan kullanıcı iki komisyon kadar zarar etmiş görünüyor (kâr/zarar ve liderlik tablosu)
- [ ] Bot işlemleri de komisyonlu kaydediliyor
- [ ] Eski işlemler `Fee = 0` ile duruyor, sayfalar bozulmuyor
- [ ] Backtest özeti toplam komisyonu gösteriyor. Aynı aralıkta komisyonlu net kâr, komisyonsuzdan
      tam olarak toplam komisyon kadar düşük.
- [ ] Testler: alım/satım komisyon hesabı, yetersiz bakiye sınırı, ortalama maliyet, backtest toplam komisyonu

---

## 2. Limit Emirleri + Piyasa Fiyatının Sunucuda Belirlenmesi (Zor)

**Bu görev ne işe yarıyor?**

Bugün sadece "şimdi, şu anki fiyattan al/sat" yapılabiliyor. Gerçek borsalarda en çok kullanılan emir
türü **limit emri**dir: "BTC 60.000$'a düşerse 0,1 BTC al" ya da "ETH 4.000$'a çıkarsa sat" dersin. Emir
bekler, fiyat o seviyeye gelince kendiliğinden gerçekleşir.

*Basit benzetme:* Mağazaya "bu ayakkabı 1.000 TL'ye düşerse beni ara, alırım" diye not bırakmak gibi.
Sen başka işle uğraşırken indirim gelince ayakkabı senin olur.

**Önce düzeltilmesi gereken bir açık (bu görevin parçası):** `POST /api/Portfolio/buy` ve `sell` uçları
işlem fiyatını **istemciden** alıyor. `TradeRequest.Price`, `TradeForm.jsx`'te ekrandaki canlı fiyattan
doluyor. Swagger ya da Postman'den `"price": 1` gönderen biri 1 dolara BTC alabilir. Limit emri
eklemeden önce piyasa emirlerinin fiyatı sunucuda, `IBinancePriceService` ile belirlenmeli. Aksi halde
limit emri bu açığın yanında anlamsız kalır.

**Önce oku:** `Controllers/PortfolioController.cs`, `Services/PortfolioService.cs`,
`Services/BinancePriceService.cs` (`GetPricesAsync`: birden fazla sembolü tek istekte çeker),
`Services/PortfolioSnapshotService.cs` ve `Services/AlertMonitorService.cs` (arka plan servisi deseni,
`IClock`), `Services/RealtimeNotifier.cs` (`IRealtimeNotifier`), `TradeForm.jsx`, `Portfolio.jsx`.

**Yapılacaklar**

*Parça A — Piyasa emri fiyatı sunucuda*
- `buy` / `sell` uçları fiyatı artık `IBinancePriceService`'ten alsın. `TradeRequest.Price` kaldırılsın.
  Frontend'in gönderdiği fiyat yok sayılmasın, hiç gönderilmesin.
- Yanıtta gerçekleşen fiyat dönsün. `TradeForm` "~ tahmini" fiyatı gösterip gerçekleşeni sonuç olarak yazsın.
- Binance'ten fiyat alınamazsa işlem yapılmasın, 503 ve anlaşılır bir mesaj dönsün.

*Parça B — Limit emirleri*
- `Models/Order.cs`: `UserId`, `Symbol`, `Side` (Buy/Sell), `LimitPrice`, `Quantity`, `Status` (`Open`,
  `Filled`, `Cancelled`), `CreatedAt`, `FilledAt`, `FilledPrice`, `TransactionId` (gerçekleşince oluşan
  işlem). `(Status, Symbol)` için index. Migration.
- **Bakiye / coin ayırma (en önemli kısım):**
  - Limit **alım** emri verilince `adet × limit fiyatı + komisyon` kadar USD kullanıcının bakiyesinden
    **hemen ayrılır**. İptal edilirse geri verilir.
  - Limit **satım** emri için, kullanıcının o coindeki "kullanılabilir" miktarı, açık satım emirlerindeki
    miktar düşülerek hesaplanır. Böylece 1 BTC'si olan biri 1'er BTC'lik iki satım emri veremez.
  - Hangi yöntemi seçtiğini (bakiyeden düşmek mi, ayrı "ayrılmış bakiye" alanı mı) PR'da gerekçelendir.
- Uçlar (yeni `OrdersController`, `[Authorize]`):
  - `POST /api/Orders`: emir verir. Doğrulamalar: pozitif adet ve fiyat, takip edilen sembol, yeterli
    bakiye/coin, kullanıcı başına en fazla 20 açık emir.
  - `GET /api/Orders?status=Open`: yalnızca kendi emirleri.
  - `DELETE /api/Orders/{id}`: iptal. Yalnızca kendi emri ve yalnızca `Open` ise.
- `Services/LimitOrderMonitorService.cs` (arka plan servisi, örn. 15 saniyede bir):
  - Açık emirlerin sembollerinin fiyatlarını **tek seferde** çeker.
  - Alım emri için `fiyat <= LimitPrice`, satım emri için `fiyat >= LimitPrice` ise emri **limit
    fiyatından** gerçekleştirir.
  - Gerçekleştirme `PortfolioService` üzerinden ve Görev 1'deki komisyonla yapılır.
- **Aynı emir iki kez gerçekleşmemeli.** Servis iki kez üst üste çalışsa ya da kullanıcı tam o anda iptal
  etse bile emir ya gerçekleşmiş ya da iptal edilmiş olmalı, ikisi birden değil. EF Core'da
  `RowVersion` (concurrency token) ya da `Status == Open` koşullu güncelleme kullan. Testle göster.
- Emir gerçekleşince kullanıcıya SignalR ile anlık bildirim (`IRealtimeNotifier`) ve e-posta gitsin
  (mevcut bildirim tercihine uyarak).
- Frontend:
  - `TradeForm.jsx`'e **Piyasa / Limit** sekmesi; limitte fiyat alanı.
  - `Portfolio.jsx`'e "Açık Emirler" tablosu (sembol, yön, fiyat, adet, tarih, İptal butonu) ve
    gerçekleşen/iptal edilen emirler için kısa bir geçmiş.
  - Metinler TR/EN.

**Kapsam dışı (bu hafta yapılmayacak):** stop / stop-limit emri, süreli emir (GTC dışı), kısmi
gerçekleşme. Emir ya tamamen gerçekleşir ya hiç.

**Kabul kriterleri**
- [ ] Swagger'dan `price` alanıyla gönderilen alım isteği, gönderilen fiyatı değil Binance'in güncel fiyatını kullanıyor
- [ ] Limit alım emri verilince bakiye hemen düşüyor, iptal edilince aynen geri geliyor
- [ ] 1 BTC'si olan kullanıcı toplam 1 BTC'yi aşan satım emirleri veremiyor
- [ ] Fiyat limit seviyesine gelince emir 15 saniye içinde gerçekleşiyor; işlem geçmişinde limit
      fiyatından ve komisyonuyla görünüyor
- [ ] Emir gerçekleşince sayfa yenilenmeden bildirim geliyor ve açık emirler tablosu güncelleniyor
- [ ] Başka kullanıcının emri listelenemiyor ve iptal edilemiyor (404)
- [ ] Testler: eşleşme koşulları (alım/satım, tam sınır değeri), bakiye ayırma ve iadesi, aynı emrin iki
      kez gerçekleşmemesi, iptal ile gerçekleşmenin çakışması, yetkisiz erişim

---

## 3. DCA Botu

**Bu görev ne işe yarıyor?**

DCA (Dollar Cost Averaging, "maliyet ortalaması"), kripto botlarının en yaygın türüdür (Pionex, 3Commas,
Binance "Auto-Invest"). Fiyata bakmadan, belirli aralıklarla, sabit tutarda alım yapar. Örneğin "her 24
saatte bir 50$'lık BTC al". Fiyat düşükken daha çok, yüksekken daha az coin alınır. Zamanla ortalama
maliyet dengelenir. Bizdeki botlar şu an yalnızca RSI / EMA sinyaliyle alıp satıyor.

*Basit benzetme:* Her ay maaş günü kumbaraya 500 TL atıp altın almak gibi. Altının o gün ucuz mu pahalı
mı olduğunu düşünmezsin, düzenli alırsın.

**Önce oku:** `Models/TradingBot.cs` (`BotStrategy`, `Validate()`), `Services/BotMonitorService.cs`
(strateji dallanması, `ProcessEmaBotSignalAsync` örneği), `Services/BotAutoTradeExecutor.cs`,
`Services/BotService.cs`, `DTOs/BotDtos.cs`, `Services/BacktestService.cs`,
`frontend/src/pages/Bot/Bot.jsx`, `BacktestReport.jsx`.

**Yapılacaklar**
- `BotStrategy` enum'una `Dca = 2`. `TradingBot`'a şu alanlar (hepsi nullable, yalnızca DCA botlarında dolu):
  - `DcaAmountUsd`: her alımda harcanacak USD
  - `DcaIntervalHours`: alım aralığı (1, 4, 12, 24, 168 gibi)
  - `DcaMaxTotalUsd`: isteğe bağlı toplam bütçe sınırı
  - `NextDcaRunAt`: bir sonraki alım zamanı

  Migration'da mevcut botlar etkilenmesin.
- **Miktar USD cinsinden:** DCA'da `TradeQuantity` (coin adedi) değil, harcanacak USD verilir. Alınacak
  adet o anki fiyattan hesaplanır (`DcaAmountUsd / fiyat`). Komisyon dahil toplam `DcaAmountUsd`'yi
  aşmamalı. Hesabı açıkça yorumla.
- `TradingBot.Validate()`:
  - Tutar en az 10$ olmalı.
  - Aralık izin verilen değerlerden biri olmalı.
  - `DcaMaxTotalUsd` verilmişse `DcaAmountUsd`'den küçük olamaz.
  - DCA botunda stop-loss / take-profit ve RSI/EMA alanları reddedilsin. Bu hafta DCA yalnızca alım
    yapar, satmaz.
- `BotMonitorService`: DCA botları için `NextDcaRunAt <= şimdi` ise alım yap, sonra `NextDcaRunAt`'i bir
  aralık ileri al. Tasarım kuralları:
  - **Uygulama kapalı kaldıysa** (örn. 3 gün), kaçırılan alımlar topluca yapılmasın: **tek alım** yapılıp
    bir sonraki zaman şimdiden itibaren hesaplansın. Nedenini koda yorum olarak yaz.
  - **Bakiye yetersizse** alım yapılmasın, sinyal `Failed` olarak kaydedilsin, kullanıcıya bir kez
    bildirim gitsin, bot çalışmaya devam etsin.
  - **Bütçe sınırına** ulaşılınca bot kendini durdursun (`IsActive = false`) ve kullanıcıya bildirsin.
  - Zaman için `IClock` kullan ki testlerde beklemeden ilerletilebilsin.
- Bot listesi / performans: DCA botu için toplam yatırılan USD, toplam alınan coin, ortalama maliyet,
  şu anki değer ve kâr/zarar (%).
- **Backtest:** DCA botu için seçilen aralıkta her `DcaIntervalHours`'ta bir, o anki mum kapanışından
  alım simüle edilsin. Özet şunları içersin:
  - toplam yatırılan, alınan coin, ortalama maliyet, dönem sonu değer, kâr/zarar
  - **karşılaştırma:** aynı toplam tutar dönemin başında tek seferde yatırılsaydı sonuç ne olurdu.
    Bu, DCA'nın işe yarayıp yaramadığını gösteren asıl bilgi.

  #106'nın metrik yapısına uyacak şekilde ekle.
- Frontend `Bot.jsx`:
  - Strateji seçicide **DCA** seçeneği.
  - Seçilince yalnızca tutar, aralık (açılır liste) ve isteğe bağlı bütçe alanları görünsün.
  - Bot kartında "Sonraki alım: …" ve toplam yatırılan.
  - `BacktestReport`'ta DCA özeti ve "tek seferde yatırım" karşılaştırması.
  - Metinler TR/EN.

**Kabul kriterleri**
- [ ] "Her 1 saatte 20$ BTC" botu kurulunca ilk alım hemen, sonrakiler saatte bir yapılıyor; her alım
      işlem geçmişinde komisyonuyla görünüyor
- [ ] Komisyon dahil her alımın toplam maliyeti `DcaAmountUsd`'yi aşmıyor
- [ ] Uygulama birkaç saat kapalı kalıp açılınca kaçırılan alımlar topluca değil, tek alım olarak yapılıyor
- [ ] Bakiye yetersizken bot çökmüyor, alım `Failed` kaydediliyor, bakiye gelince devam ediyor
- [ ] Bütçe sınırına ulaşan bot kendini durduruyor ve kullanıcı bilgilendiriliyor
- [ ] Mevcut RSI / EMA botları bu değişiklikten etkilenmiyor
- [ ] Backtest DCA özetini ve tek seferde yatırım karşılaştırmasını doğru gösteriyor (bilinen kısa bir mum
      dizisiyle elle doğrulanmış bir test)
- [ ] Testler: adet/komisyon hesabı, zamanlama (`IClock` ile), kaçırılan alım, yetersiz bakiye, bütçe sınırı, doğrulama kuralları

---

## Genel Kurallar (tüm görevler için)

- Her görev için **ayrı Issue, ayrı branch, ayrı PR**; PR açıklamasında "Closes #<issue-no>".
- PR açmadan önce yerelde `dotnet build`, `dotnet test`, `npm test` ve `npm run build` hatasız geçmeli.
  **CI yeşil olmadan** Sema'ya review için haber verme.
- Üç görev de migration ekliyor. Migration'ı **güncel `main` üzerinde** oluştur. Çakışma olursa
  `dotnet ef migrations remove` ile geri alıp `main`'i aldıktan sonra yeniden oluştur.
- Para hesaplarında yalnızca `decimal` kullan (`double` değil). Yuvarlama gerekiyorsa nerede ve kaç
  basamağa yuvarladığını yorumla yaz.
- Kullanıcıya görünen her yeni metin **TR + EN** olarak `LanguageContext`'e eklenmeli.
- Davranışı değişen her şey README'de güncellenmeli ("Sanal Portföy", "Alım-Satım Botu", "API Uçları").
- Yeni bir **runtime paketi** (npm `dependencies` / NuGet) eklemen gerekirse **önce Sema'ya sor**. Bu
  haftanın görevleri yeni paket gerektirmiyor.
- Yeni davranışın testini yazmadan PR açma; "testi sonra eklerim" PR'ı kabul edilmez.
- Takıldığın ya da bir kabul kriterini farklı yorumladığın yerde tahmin yürütmek yerine Issue'ya / PR'a yaz.
