# Değişiklik günlüğü

## v2.4 · Aralık 2026

Yeni
- **Canlı "müşteri kaçıyor" uyarısı:** sokak noktası etiketlerinde o gün kaçan müşteri için ✗ sayacı; yeni kayıptan sonra ~12 sn işaret üçgene döner. Yalnızca okur, simülasyon değişmez.
- **Renk dışı durum işaretleri:** etiket noktaları yuvarlak (iyi), baklava (dikkat), üçgen (sorun) şekliyle de ayrışır.
- **Yumuşak ilk gün:** eğitimden sonra tek cümlelik yönlendirme; ilk gün sonu özetinde tek odaklı ipucu.

Değişmeyenler: oyun dengesi, puanlama, simülasyon ve kayıtlar (yeni kayıt anahtarı yok).

## v2.3 · Aralık 2026

Yeni
- **Fırın defteri:** ana ekrandaki "Defter" bağlantısı toplam istatistikleri (biten oyun, zafer, çalışılan gün, satılan parça, altın pişirme, sözleşme, rekor gün cirosu) ve altı rozeti gösterir. Kayıt `arena.simitfirini.career` anahtarında tutulur; `?auto`, `?nosave` ve `?demo` koşuları buraya yazmaz.
- **Rekor gün ve rozet bildirimi:** gün sonu özeti yeni rekor gün cirosunu ve yeni kazanılan rozetleri gösterir; rozet kazanınca bildirim ve kısa bir zil sesi çıkar.
- **Titreşim geri bildirimi:** altın pişirme, yanık ve sözleşme sonuçlarında kısa titreşim. Erişilebilirlik "Titreşim" anahtarına uyar, "Hareketi azalt" açıkken çalışmaz.

Değişmeyenler: oyun dengesi, puanlama, simülasyon ve mevcut `arena.simitfirini.*` anahtarları. Eski kayıtlarla devam çalışır.

## v2.2 · Aralık 2026

Yeni ve iyileştirmeler
- **Telefonda Gün Planı:** Tedarik ve Sokak tabloları dar ekranlarda (≤520 px) kart düzenine geçerek yatay taşmayı önler; chibi çalışanlara dokunarak seçim ölçekli gövde yüksekliğine göre iyileştirildi.
- **Erişilebilirlik yazı boyutu:** Erişilebilirlik penceresindeki yazı boyutu ayarı (`--arena-text-scale`) artık oyun arayüzüne (menüler, paneller, tablolar, bildirimler ve eğitim kartı) uygulanır.
- **Kara tahta onay penceresi:** Yeniden başlama onayı yerleşik tarayıcı `confirm()` diyaloğu yerine oyun temasına uygun özel kara tahta penceresiyle (`Esc` ile kapatılabilir) açılır.
- **WebGL bağlam kurtarma ve düşük kalite iyileştirmesi:** Grafik bağlamı kesildiğinde oyun güvenle duraklatılıp bağlam geri geldiğinde yenilenir; Düşük kalite seçildiğinde tam ekran bulanıklık (`#dof`) ve gren katmanı kapatılır.

Düzeltme
- **Kâğıt panel ve açılır menü kontrastı:** Tanımsız `--paper-ink`, `--paper-dim` ve `--paper-mute` CSS değişkenleri tanımlandı; açılır liste seçenekleri okunur hâle getirildi.
- **Ses ve müzik zamanlayıcısı:** Sokak uğultusu LFO kazancı düzeltildi, müzik kapalıyken zamanlayıcı artık durur (`musicStop`), uzun sekme gecikmelerinde nota patlaması önlendi ve duraklatma ekranı açıkken sekme dönüşünde ses erken başlamaz.
- **Atama ve akış hataları:** İşçiyi Dükkân'a bırakınca bildirim artık doğru biçimde "Boşta" gösterir; işçi seçiliyken atanabilir olmayan Dükkân ve Raflar yeşil hedef olarak vurgulanmaz; sözleşme kabulünde çift ses efekti kaldırıldı; gün sonu (`summary`) kaydından devamda ertesi gün planı otomatik açılır.
- **Kayıt, portal ve güvenlik:** `?auto`/`?nosave`/`?demo` koşuları artık oyuncunun kayıt/en iyi skor verisini ezmez; eğitim durumu yalnızca ad-alanlı `arena.simitfirini.tutDone` anahtarına yazılır; bitiş kartındaki "Başka oyun" bağlantısı oyun portallarında gizlenir; çalışan adları HTML çıktısında kaçırılır.
- **Performans ve SRI:** 3B chibi katmanı etkinken gizli prosedürel kalabalık güncellenmez, boş parçacık sistemleri GPU'ya tampon yüklemez, SRI hash'i olmayan `RoomEnvironment.js` dinamik yüklemesi kapatıldı (`ortam: 0`), `?noassets` artık 3B stil dokularını da atlar.

Teknik
- `project-meta.json` sürümü 2.2.0; `tests` ve `docs.changelog` alanları güncellendi.

Değişmeyenler: oyun dengesi, kurallar, dosya yolları ve mevcut `arena.simitfirini.*` kayıt anahtarları. Eski kayıtlarla devam çalışır.

## v2.1 · Kasım 2026

Yeni
- **Son koşular:** bitirdiğin her oyunun (zafer, iflas ya da süre doldu) günü, kasası ve itibarı bu cihazda saklanır; son 10 oyun ana ekrandaki "Son koşular" penceresinde listelenir. Günlük meydan okuma koşuları "(günlük)" diye işaretlenir. Otomatik bot (`?auto`) ve kayıtsız modlar listeye yazmaz.
- **Sürüm etiketi ve Yenilikler penceresi:** ana ekranda `v2.1 · Kasım 2026 · Yenilikler`; tıklayınca bu sürümün maddeleri açılır (Esc ile kapanır, TR/EN).
- **Diğer oyunlar bağlantısı:** ana ekranda https://furkiozknn.github.io/ adresine bağlantı (oyun portallarında gizlenir).

Düzeltme
- **Telefonda ana ekran:** dikey telefonda Ayarlar ve Dil düğmeleri ekranın altında kalıyor, kaydırmadan görünmüyordu (390x844'te alt kenar 861 px). Logo ve açıklama listesi sıkıştırıldı; kısa telefonlarda (yükseklik 800 px ve altı) açıklama listesi gizlenir, düğmeler ilk ekrana sığar.

Teknik
- `tools/duman.mjs`: ana ekran, Yenilikler, Son koşular (boş, dolu, bozuk kayıt), oyuna geçiş ve telefon görünümü için duman testi.
- `project-meta.json` sürümü 2.1.0.

Değişmeyenler: oyun adresi, dosya yolları, localStorage anahtarları (`arena.simitfirini.*`; yalnızca yeni `runs` eklendi) ve oynanış. Eski kayıtla açılış çalışır.
