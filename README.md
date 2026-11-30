# Bilişim Kulübü Sunucusu

- **Ad Soyad:** İlayda Çakar
- **Port:** 8031

## Adımlarda Yapılanlar

- **Adım 0:** GitHub'da herkese açık `bsat-kulup-sunucu` deposunu oluşturdum, SSH anahtarımı ekleyip depoyu Ubuntu'ya klonladım ve `kanitlar/` klasörünü açtım.
- **Adım 1:** `free`, `df`, `nproc` ve `ip` komutlarıyla bilgisayarın bellek, disk durumu, çekirdek sayısı ve IP bilgilerini kontrol edip kaydettim.
- **Adım 2:** `kulup` grubunu oluşturup kendi kullanıcımı gruba ekledim; `/srv/kulup` klasörünü açarak sahipliğini ve `drwxrwxr-x` izinlerini ayarladım.
- **Adım 3:** Nginx'i kurdum, ayar dosyasından portu `8031` ve kök klasörü `/srv/kulup` olarak değiştirip servisi başlattım.
- **Adım 4:** `duyurular.txt` dosyasındaki duyuruları okuyup `/srv/kulup/index.html` sayfasını oluşturan `duyuru.sh` betiğini tamamladım, çalıştırma izni verdim ve `crontab` ile 5 dakikada bir çalışacak şekilde ayarladım.
- **Adım 5:** `ss` ile `8031` portunun dinlendiğini kontrol ettim; `curl -I` ve tarayıcıdan istek atarak sayfanın `200 OK` koduyla açıldığını gördüm.
- **Adım 6:** `journalctl` ve `tail` komutlarıyla Nginx servis günlüğünün ve erişim günlüğünün (`access.log`) son 5 satırını alıp istekleri inceledim.
- **Adım 7:** Ev dizinimde `yedek` klasörü oluşturup `/srv/kulup` klasörünü `tar` ile tarihli `.tar.gz` arşivine yedekledim ve içeriğini listeledim.
- **Adım 8:** Tüm adımların çıktılarını ayrı commit'ler halinde GitHub'a yükledim ve yaptığım işlemleri `README.md` dosyasında özetledim.

## Yapay Zekâ Kullanımı

Yapay zekâyı `duyuru.sh` betiğindeki eksik satırları tamamlarken, WSL'de `systemd` kapalı olduğu için yaşadığım servis hatalarını çözerken ve aldığım komut çıktılarının ödeve uygun olup olmadığını kontrol ederken kullandım. Tüm komutları terminalde kendim çalıştırıp sonuçlarını inceledim.
