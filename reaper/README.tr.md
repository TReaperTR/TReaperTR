[← TReaperTR](../README.tr.md)　·　[English](./README.md)　·　[Discord topluluğu](https://discord.com/servers/549470467522560011)　·　[Komutlara bak](https://reaperguild.com/rehber/komutlar)

# Kahya Jr. ile ReapeR’da bir akşam

Bir arkadaşın zindan için ekip arıyor. Bir başkası açık artırmadaki eşyasını kontrol etmek istiyor. Sen ise sadece sesli sohbete girip arkadaşlarınla bir tahmin oyunu oynamaya geldin. ReapeR için geliştirdiğim Discord botu Kahya Jr. bu üçüne de aynı sunucuda yer veriyor.

## Bir ekibin zindan yolculuğu

[![Seferin yolu. Web lobisinde buluş, sesli odaya geç, Discord’daki sefer başlığından devam et.](../assets/expedition-tr.png)](https://reaperguild.com/rehber/zindan)

1. **Web’de ekip bul.** Zindanları ekip büyüklüğüne, süreye veya aradığın eşyaya göre incele. İlk altı zindan türü için siteden lobi kurabilir veya açık bir lobiye katılabilirsin.
2. **Discord’da hazır ol.** Ekip aynı sesli odada buluşur. Herkes hazır olduğunu bildirince sefer Discord’daki zindan panelinden başlatılır. Panele `/hunter` → Aktiviteler → Savaşlar → Zindan yolundan ulaşılır.
3. **Kararı ekibinle ver.** Kahya Jr. sefer için bir başlık açar. Burada olay kartı, karar düğmeleri ve ekip sohbeti yan yanadır. Sonuçlar teslim edildiğinde başlık arşivlenir. Discord başlığı açılamazsa sefer kanaldaki karttan devam eder.

Diyelim ki iki grup aynı zindana girdi. Bir grubun verdiği kararın öbürünün ekranına düşmemesi gerekiyor. Bunun için sohbeti ve seçimleri her ekibin kendi seferine bağlıyorum.

[Zindan rehberi](https://reaperguild.com/rehber/zindan) · [İlk haftanın yol haritası](https://reaperguild.com/rehber/baslangic)

## Bir karakterin farklı yolları

- **İlk av.** `/hunter` ile Savaşçı, Suikastçı, Büyücü, Şifacı, Tank veya Okçu seç. Yeteneklerini geliştir, ekipmanını düzenle. `/avlan` içindeki Canavar Defteri karşılaştığın türleri gösterir. [Sınıflar](https://reaperguild.com/rehber/rpg) · [Kapı Avı](https://reaperguild.com/rehber/avlan) · [Gölge Ordusu](https://reaperguild.com/rehber/golge-ordusu)
- **Rekabet.** `/arena` üzerinden 1’e 1 düello veya 2’ye 2 takım karşılaşması seç. Sıra tabanlı karşılaşmalarda hamleni ve hedefini sen belirlersin. İki yarışın sıralamaları ayrıdır. [Arena](https://reaperguild.com/rehber/arena)
- **Keşif.** `/kule` ile Hiçlik Kulesi’nin 20 katında rota seç. Tehdit Operasyonlarında saha olaylarına karar ver ve farklı tehdit ailelerinin karşılıklarını gör. [Kule](https://reaperguild.com/rehber/kule) · [Tehdit Operasyonları](https://reaperguild.com/rehber/boss)
- **Sezon.** `/sezon` içinde bu haftanın sıralamasıyla ay boyunca ilerlediğin ödül yolunu ayrı ayrı görürsün. Haftalık sıralama yalnızca o hafta kazandığın puanları sayar. [Sezon nasıl işler?](https://reaperguild.com/rehber/sezon)

## Bir malzemenin yolculuğu

Bir madenci `/meslek` ile çalışıp malzeme toplar. O malzemeyi arayan oyuncu `/pazar` üzerinden alım ilanı verebilir. Satıcı sabit fiyat belirleyebilir veya açık artırma başlatabilir. İki arkadaş kendi aralarında anlaşmışsa `/takas` ile alıcının onayını alarak doğrudan aktarım yapabilir.

Klan tarafında ise oyuncular ortak binaları geliştirir, kervanlara çıkar ve bölgeler için mücadele eder. Bir ekip av hedefini izlerken diğeri aynı haftanın klan görevine odaklanabilir.

[Meslekler](https://reaperguild.com/rehber/meslekler) · [Demirci](https://reaperguild.com/rehber/demirci) · [Pazar](https://reaperguild.com/rehber/pazar) · [Klanlar](https://reaperguild.com/rehber/klanlar) · [Klan cepheleri](https://reaperguild.com/rehber/klan-cepheleri)

## Sohbet için gelenler

**Arkadaş grubuyla kısa bir oyun.** `/tahmin-et` ile beş görsellik bir tur aç. İster bireysel yarış ister iki eşit takım seç. Anime, karakter, film ve dizi sorularını karıştırabilirsin. Daha uzun bir oyun için [Vampir Köylü](https://reaperguild.com/rehber/vampir) lobisinde gizli roller, gece kararları ve gündüz tartışmaları var.

**Kendi odan ve profilin.** `/ozel-oda` ile beş kişilik süreli bir oda kurabilir, üyelerini ve ortak puan havuzunu yönetebilirsin. `/ses` sesli kanallarda geçirdiğin süreyi, `/mesaj` farklı dönemlerdeki sohbet hareketini, `/bilgi` ise profilinin özetini gösterir.

**Sunucu ekibi.** Üyeler `/rapor` ile sorunları yetkililere iletir. Ekip kendi yetkisine göre etkinlik başlatır, yoklama alır, görevleri takip eder ve moderasyon kayıtlarını inceler. [Rehberdeki 46 komut](https://reaperguild.com/rehber/komutlar) üye ve yetkili komutlarını birlikte kapsar.

## Hangi bölüm açık kaynak?

Kahya Jr. ve [ReapeR sitesi](https://reaperguild.com/) aynı oyuncu kayıtlarını kullanıyor. Botu TypeScript ve discord.js ile, web tarafını Next.js ile geliştiriyorum. Verileri PostgreSQL’de tutuyorum.

Botun ve sitenin kaynak kodları özel. [ReapeR Rewards](https://github.com/TReaperTR/reaper-rewards/blob/main/README.tr.md), günlük ödül fikrinden yola çıkarak geliştirdiğim bağımsız bir örnek. Bot ve web aynı oyuncunun günlük hakkına baktığında ne olduğunu örnek verilerle deneyebilirsin. Discord hesabı veya gerçek üye kaydı gerekmez.

[Topluluğa katılma rehberi](https://reaperguild.com/rehber/katil) · [Tüm rehberler](https://reaperguild.com/rehber) · [Profile dön](../README.tr.md)
