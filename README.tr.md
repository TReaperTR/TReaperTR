[![TReaperTR · Finans uygulamaları ve oyun sistemleri](./assets/profile.svg)](https://reaperguild.com/)

[**English**](./README.md) · [Vardenk](https://github.com/TReaperTR/Vardenk) · [ReapeR Rewards](https://github.com/TReaperTR/reaper-rewards) · [Topluluk](https://reaperguild.com/)

Finans araçları ve oyun sistemleri tasarlıyorum. İşe, bir esnafın ev bütçesinden dükkân kasasına geçmesi ya da bir oyuncunun ödül düğmesine iki kez dokunması gibi günlük durumlardan başlıyorum. Bu senaryoları kodlarken ve test ederken yapay zekâdan yararlanıyorum.

İki açık kaynak projenin bakımını üstleniyorum. **Vardenk** ve **ReapeR Rewards** projelerini örnek verilerle deneyebilirsin.

## [Vardenk](https://github.com/TReaperTR/Vardenk) · Kişisel bütçe ve işletme kasası

<img src="./assets/vardenk.svg" align="right" width="68" height="68" alt="Vardenk">

**Bir esnaf ev bütçesiyle dükkânın kasasını aynı telefondan takip edebilir mi?** Vardenk bu kayıtları ayrı profillerde tutuyor. Android, masaüstü ve tarayıcıdaki ortak Türkçe arayüzle çevrimdışı harcama kaydı, Türkçe arama ve Excel'e aktarım yapılabiliyor.

Kaynak kodunu 8.0.0 sürümünde açtım. [Sürüm notlarında](https://github.com/TReaperTR/Vardenk/blob/main/CHANGELOG.md) önceki geliştirme süreci de var. Otomatik kontrollerde profillerin ayrı kalması, uygulama kapanıp açıldığında kayıtların korunması ve 10.000 örnek işlemde arama sınanıyor.

[Vardenk’i örnek işlemlerle dene](https://treapertr.github.io/Vardenk/) · [Kurulum](https://github.com/TReaperTR/Vardenk) · [Kontroller](https://github.com/TReaperTR/Vardenk/actions/workflows/verify.yml) · [Ortak modüller](https://github.com/TReaperTR/Vardenk/tree/main/src/core)

## [ReapeR Rewards](https://github.com/TReaperTR/reaper-rewards) · Günlük topluluk ödülleri

Oyuncu Discord’da ödül durumuna baktı. Telefonundan siteyi açtı, bağlantı yavaş olduğu için düğmeye iki kez dokundu. **İkinci dokunuşta ne görmeli?**

Benim cevabım ilk işlemin makbuzu. Araç, her toplulukta oyuncu başına günde tek ödül kaydediyor. Daha zor bir durum da var. Gece yarısından sonra eski sekme isteği tekrarlarsa oyuncunun yeni gün için kazandığı hak korunuyor.

| Deneyebileceğin şey | Ne göreceksin? |
| --- | --- |
| [Türkçe denemeyi çalıştır](https://github.com/TReaperTR/reaper-rewards/blob/main/README.tr.md) | İki dokunuş, aynı makbuz ve toplam 10 puan. |
| [Bot ve site örneğini incele](https://github.com/TReaperTR/reaper-rewards/blob/main/examples/bot-and-web.js) | Bot durumu okurken site ödülü veriyor. |
| [Testleri incele](https://github.com/TReaperTR/reaper-rewards/blob/main/test/ledger.test.js) · [Sonuçları gör](https://github.com/TReaperTR/reaper-rewards/actions/workflows/test.yml) | Sekiz ayrı bağlantı aynı günlük ödülü eşzamanlı istiyor. |

Bu açık kaynak projenin bakımını ben üstleniyorum. Fikir [ReapeR’daki Günün Mührü](https://reaperguild.com/rehber/gunun-muhru) sisteminden doğdu. Buradaki yeni uygulama topluluktan bağımsız çalışıyor ve örnek veriler kullanıyor.

## Oyuncular için geliştirdiklerim

**[Discord botu](https://reaperguild.com/rehber/sezon)** · [ReapeR topluluğu](https://discord.com/servers/549470467522560011) için geliştirdiğim botla oyuncular Discord üzerinden sezon ilerlemesini ve haftalık hedeflerini takip edip ödüllerini alabiliyor.

**[Topluluk sitesi](https://reaperguild.com/hakkimizda)** · Üyeler anime keşfedebiliyor, test çözebiliyor ve oyun ilerlemesini takip edebiliyor. [Oyuncu rehberleri](https://reaperguild.com/rehber) sistemlerin nasıl çalıştığını gösteriyor.

**Roblox** · İki oyun üzerinde eşzamanlı çalışıyorum. İkisi de geliştirme aşamasında.

Botun, sitenin ve oyunların kaynak kodları özel depolarda. [Vardenk](https://github.com/TReaperTR/Vardenk/issues/new/choose) ve [ReapeR Rewards](https://github.com/TReaperTR/reaper-rewards/issues/new/choose) hakkında Türkçe veya İngilizce geri bildirim bırakabilirsin. Lütfen örneklerinde hayali veriler kullan.
