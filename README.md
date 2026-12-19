# BSAT Dönem Ödevi — Kulüp Sunucusu

- **Ad Soyad:** Emre Güzel
- **Port:** 8065
- **Ortam:** macOS üzerinde Multipass ile Ubuntu 26.04 LTS (`bsat`)

## Yapılan Adımlar

- **Adım 0 (Depo ve SSH Hazırlığı):** GitHub üzerinde herkese açık `bsat-kulup-sunucu` deposunu oluşturdum. Ubuntu sanal makinesinde SSH anahtarı üretip GitHub hesabıma ekledim, Git kullanıcı adımı/e-postamı ayarladım ve depoyu `~/kulup-sunucu` klasörüne klonladım.
- **Adım 1 (Makineyi Tanıma):** `free -h`, `df -h /`, `nproc` ve `ip -br a` komutlarıyla makinenin bellek, kök disk kullanımı, işlemci çekirdeği sayısı ve IPv4 adresi (`192.168.252.2`) bilgilerini sırayla `kanitlar/1-makine.txt` dosyasına kaydettim.
- **Adım 2 (Kulüp Klasörü ve İzinler):** `kulup` grubunu oluşturup `ubuntu` kullanıcısını bu gruba ekledim. `/srv/kulup` klasörünü açıp sahibini `ubuntu`, grubunu `kulup`, izinlerini ise `775` (`drwxrwxr-x`) olarak ayarladım ve `kanitlar/2-klasor.txt` kanıtını aldım.
- **Adım 3 (Nginx Web Sunucusu):** `apt` ile Nginx kurdum ve `/etc/nginx/sites-available/default` dosyasında yalnızca portları `8065` ve kök dizini `/srv/kulup` olacak şekilde güncelledim. `nginx -t` testi geçtikten sonra servisi yeniden başlatıp açılışta otomatik çalışacak şekilde etkinleştirdim (`kanitlar/3-nginx.txt` ve `kanitlar/3-nginx-ayar.txt`).
- **Adım 4 (Duyuru Betiği ve Cron):** `duyurular.txt` içine kulüp duyurularını yazdım; `duyuru.sh` betiğindeki satır sayısı (`cat "$KAYNAK" | wc -l`) ve tarih (`date`) satırlarını tamamlayıp çalıştırma izni verdim. Betiği `crontab` ile her 5 dakikada bir tam yoluyla çalışacak şekilde ayarladım ve yeni duyuru ekleyerek otomatik güncellendiğini doğruladım (`kanitlar/4-cron.txt`).
- **Adım 5 (Ağdan Kontrol):** `ss -tln | grep 8065` ile sunucunun 8065 portunu dinlediğini, `curl -sI http://localhost:8065` ile `HTTP/1.1 200 OK` yanıtı döndüğünü ve Mac üzerinden `http://192.168.252.2:8065` adresinden sayfaya erişilebildiğini doğruladım (`kanitlar/5-ag.txt`).
- **Adım 6 (Günlükler):** `journalctl -u nginx` ile servis günlüğünün son 5 satırını ve `/var/log/nginx/access.log` dosyasından erişim günlüğünün son satırlarını `kanitlar/6-gunluk.txt` dosyasına kaydettim.
- **Adım 7 (Yedek Alma):** `~/yedek` klasörünü oluşturup `/srv/kulup` dizinini `tar -czf` ile bugünün tarihini taşıyan `.tar.gz` arşivine yedekledim; `ls -lh ~/yedek` ve `tar -tzf` çıktılarını `kanitlar/7-yedek.txt` dosyasına yazdım.
- **Adım 8 (README ve GitHub):** Her adımın sonunda ayrı Git kaydı oluşturup GitHub deposuna gönderdim ve bu `README.md` dosyasını hazırladım.

## Yapay Zekâ Kullanımı

Bu ödev sürecinde yapay zekâ asistanından (Antigravity / Gemini) şu konularda yararlandım:
- Mac üzerinde Multipass kurulumu ve Ubuntu sanal makinesinin başlatılması sürecinde rehberlik almak.
- Linux komutlarının, bayraklarının (`-h`, `-aG`, `-tln`, `-czf` vb.) ve terminal çıktılarının ne anlama geldiğini adım adım öğrenmek.
- Adımların ödev yönergesine uygunluğunu ve kontrol sınavına hazırlık kapsamında komut çıktılarının yorumlanmasını pekiştirmek.
