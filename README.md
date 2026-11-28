# Bilişim Kulübü Sunucusu

- **Ad Soyad:** İlayda Çakar
- **Port:** 8031

## Adımlarda Yapılanlar

- **Adım 0:** GitHub üzerinde herkese açık `bsat-kulup-sunucu` deposunu açtım, SSH anahtarımı tanımlayıp depoyu Ubuntu ortamına klonladım ve `kanitlar/` klasörünü oluşturdum.
- **Adım 1:** `free`, `df`, `nproc` ve `ip` komutlarını kullanarak sistemin bellek, disk doluluk oranı, işlemci çekirdek sayısı ve ağ arayüzü bilgilerini kontrol edip kaydettim.
- **Adım 2:** `kulup` grubunu oluşturup kullanıcımı bu gruba ekledim; `/srv/kulup` klasörünü açıp sahipliğini ve `drwxrwxr-x` erişim izinlerini ayarladım.
- **Adım 3:** Nginx web sunucusunu kurdum, yapılandırma dosyasında portu `8031` ve kök dizini `/srv/kulup` olarak değiştirip servisi çalıştırdım.
- **Adım 4:** `duyurular.txt` dosyasındaki satırları okuyup `/srv/kulup/index.html` sayfasını üreten `duyuru.sh` betiğini tamamladım, çalıştırma izni verdim ve `crontab` ile her 5 dakikada bir çalışacak şekilde ayarladım.
- **Adım 5:** `ss` ile `8031` portunun dinlendiğini doğruladım; `curl -I` ve tarayıcı üzerinden istek atarak sayfanın `200 OK` yanıtıyla açıldığını test ettim.
- **Adım 6:** `journalctl` ve `tail` komutlarıyla Nginx servis günlüğü ile `/var/log/nginx/access.log` erişim günlüğünün son 5 satırını alıp istek kayıtlarını inceledim.
- **Adım 7:** Ev dizinimde `yedek` klasörü oluşturup `/srv/kulup` dizinini `tar` ile tarihli `.tar.gz` arşivine yedekledim ve arşivin içeriğini açmadan listeledim.
- **Adım 8:** Tüm adımların kanıtlarını ayrı kayıtlar halinde GitHub'a gönderdim ve proje özetini `README.md` dosyasına yazdım.

## Yapay Zekâ Kullanımı

Yapay zekâ aracını; kabuk betiğindeki eksik satırların sözdizimini kontrol etmek, WSL ortamında `systemd` kapalı olduğu için karşılaştığım servis/izin hatalarını çözmek ve ürettiğim kanıt çıktılarının ödev isterlerine uygunluğunu doğrulamak için kullandım. Komutların tamamını terminalde kendim çalıştırıp çıktılarını inceledim.
