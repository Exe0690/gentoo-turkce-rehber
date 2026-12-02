# Linux Mint Üzerinden Gentoo Kurulumu

**AMD64 · OpenRC · stage3 · GRUB · Türkçe rehber**

> **Durum: Taslak.** Komutlar Gentoo Handbook (AMD64) ve Gentoo Wiki ile karşılaştırılarak yazıldı. Henüz gerçek donanımda veya sanal makinede uçtan uca test edilmedi; test sonrası bu not güncellenecek. Handbook sürekli güncellenen bir belgedir: bir komut burada anlatıldığı gibi çalışmazsa güncel Handbook sayfasına bak ve sorunu [Issues](../../issues) üzerinden bildir.

Bu rehber, bilgisayarında **Linux Mint** kurulu olan (ya da Mint canlı USB'siyle açılmış) bir kullanıcının, Gentoo'nun kendi kurulum ISO'sunu kullanmadan **stage3 arşiviyle** Gentoo kurmasını anlatır. Kurulum ortamı olarak Mint kullanılır ve Gentoo, `chroot` ile `/mnt/gentoo` altında hazırlanır.

## Kapsam

| Kapsanan | Kapsanmayan |
| --- | --- |
| AMD64, **OpenRC**, masaüstü/dizüstü stage3 | systemd |
| UEFI (GPT + ESP) ve BIOS/Legacy (MBR) | Secure Boot imzalama |
| Boş ikinci diske veya Mint ile aynı diske kurulum | LUKS, LVM, Btrfs, RAID |
| Dağıtım çekirdeği (`gentoo-kernel-bin`), GRUB | Elle çekirdek yapılandırma, hibernation |
| NetworkManager **veya** dhcpcd | Masaüstü ortamı, grafik sürücüsü kurulumu |

## Bu rehber nasıl okunur

- ⚠️ işareti **veri kaybettirebilecek** komutları gösterir. Bu komutları çalıştırmadan önce hedef diski ve bölümü `lsblk` çıktısıyla tekrar doğrula.
- `GENTOO_KOK_BOLUMU`, `ESP_BOLUMU`, `KOK_UUID` gibi BÜYÜK HARFLİ sözcükler **yer tutucudur**. Kendi sistemindeki gerçek değerle değiştir. Olduğu gibi yapıştırırsan komut hata verir (zarar vermez), ama değeri tahmin ederek yazma.
- Örneklerdeki `/dev/sda`, `/dev/nvme0n1` gibi adlar her bilgisayarda farklıdır. Diski adına değil **model ve kapasitesine** bakarak seç.
- Komutların nerede çalışacağı:

| Bölüm | Nerede çalışır |
| --- | --- |
| 1 – 6.5 | Mint terminalinde, `sudo` ile |
| 6.6 – 11 | **Gentoo chroot** içinde, root olarak (`sudo` yok, istem `(chroot)` ile başlar) |
| 12.1 – 12.3 | Tekrar Mint terminalinde |
| 12.4 sonrası | Yeni kurulan Gentoo'da |

## İçindekiler

1. Güvenli hazırlık
2. Disk düzenini seç ve bölümleri oluştur
3. Bölümleri biçimlendir ve bağla
4. stage3'ü indir, doğrula ve aç
5. `make.conf` temel ayarları
6. Mint'ten Gentoo chroot'una geç
7. Portage deposu, mirror ve profil
8. Saat dilimi ve Türkçe locale
9. Çekirdeği kur
10. fstab, OpenRC, hostname, ağ ve root parolası
11. GRUB önyükleyicisi
12. Chroot'tan çık, yeniden başlat, ilk açılış ve sorun giderme

---

## 1. Güvenli hazırlık

### 1.1 Yedek ve hedef disk

Bölüm tablosu değiştirme ve dosya sistemi oluşturma adımları yanlış diskte çalıştırılırsa Mint kurulumu ve kişisel dosyalar silinebilir. Başlamadan önce önemli dosyaların **başka bir fiziksel diskte veya güvenilir bir yedekte** olduğundan emin ol.

Bu bölümde **bölümleme, biçimlendirme veya silme komutu çalıştırılmaz**. Yalnızca salt okunur kontroller yapılır.

### 1.2 Oturumu ve yönetici erişimini kontrol et

```bash
findmnt -no SOURCE,FSTYPE /
```

Kök dosya sisteminin kaynağını gösterir. Canlı oturumda `overlay` benzeri bir değer, kurulu Mint'te genellikle bir disk bölümü görürsün.

```bash
sudo -v
```

Mint kullanıcı parolanla `sudo` yetkisini doğrular. Mint'te yönetici işlemleri için `sudo` kullan.

### 1.3 Mint UEFI mi BIOS mu açıldı?

```bash
if [ -d /sys/firmware/efi ]; then echo "UEFI ile açılmış"; else echo "UEFI dizini yok: Legacy BIOS ile açılmış"; fi
```

Bu komut bilgisayarın kapasitesini değil, **şu anki Mint oturumunun hangi modda açıldığını** gösterir. Sonuç Legacy çıkarsa ama Gentoo'yu UEFI kurmak istiyorsan, Mint USB'sini firmware açılış menüsünden UEFI seçeneğiyle yeniden başlat. ESP ve GRUB adımları bu sonuca göre değişir.

### 1.4 CPU, ekran kartı ve RAM

```bash
lscpu
lspci -nnk | grep -EA3 'VGA|3D|Display'
free -h
```

İşlemciyi, ekran kartını ve RAM miktarını gösterir. RAM miktarı daha sonra derleme paralelliğini (`MAKEOPTS`) seçerken gerekecek.

### 1.5 Diskleri ve bağlı bölümleri incele

```bash
sudo lsblk -e7 -o NAME,SIZE,TYPE,FSTYPE,LABEL,UUID,MOUNTPOINT,MODEL
findmnt
sudo parted -l
```

Bu üç komut yalnızca **listeler**, hiçbir şeyi değiştirmez. Gentoo için kullanacağın diski çıktıda model ve kapasiteyle eşleştir. Mint'in kök bölümünü ve varsa `/boot/efi` bağlama noktasını ayırt et.

Henüz hangi diske kuracağını bilmiyorsan burada dur. Boş bir ikinci diske kurulum ile Mint'in yanına kurulum farklı yollardır; doğru yolu gerçek `lsblk` çıktına göre seç.

### 1.6 Gerekli araçları Mint'e kur

```bash
sudo apt update
sudo apt install parted gdisk wget gnupg xz-utils tar ca-certificates gparted e2fsprogs dosfstools util-linux pciutils
```

Bu komutlar paket kurar, disk bölümlerine dokunmaz.

### 1.7 İnternet ve DNS

```bash
ip route
getent ahosts distfiles.gentoo.org
wget --spider -S https://www.gentoo.org/
```

Sırasıyla ağ geçidini, Gentoo indirme sunucusunun DNS çözümlemesini ve HTTPS erişimini sınar. Biri başarısızsa ilerlemeden önce Mint'te ağ sorununu çöz.

---

## 2. Disk düzenini seç ve bölümleri oluştur

Bölümleri grafik arayüzlü **GParted** ile oluşturacağız: diski model ve kapasiteyle seçmek, bölüm numarasını tahmin etmekten daha güvenlidir. Yeni Gentoo bölümlerini **unformatted** (dosya sistemi yazılmamış) oluştur; dosya sistemlerini bir sonraki bölümde komutla yazacağız.

### 2.1 Senaryonu seç

`/dev/sda` veya `/dev/nvme0n1` diskin tamamıdır; `/dev/sda1` veya `/dev/nvme0n1p1` bir bölümüdür.

| Senaryo | Yapılacak |
| --- | --- |
| Boş, Gentoo'ya ayrılmış **ikinci disk**, Mint **UEFI** açıldı | Bu diskte GPT oluştur; 1 GiB ESP + bir Gentoo kök bölümü |
| **Mint ile aynı disk**, Mint **UEFI** açıldı | Mevcut bölüm tablosunu ve Mint'in ESP'sini koru. Gerekirse Mint bölümünü küçült; boş alanda **yalnızca Gentoo kök bölümü** oluştur. ESP'yi **biçimlendirme** |
| Boş **ikinci disk**, Mint **BIOS/Legacy** açıldı | Bu diskte MBR (`msdos`) tablosu ve bir Gentoo kök bölümü |
| **Mint ile aynı disk**, Mint **BIOS/Legacy** açıldı | Mevcut tabloyu koru; Mint'i küçültüp boş alanda Gentoo kök bölümü oluştur |

MBR yaklaşık 2 TiB üzerindeki alanı adresleyemez; bu büyüklükteki disklerde MBR seçme. BIOS ile GPT kullanmak mümkündür fakat GRUB için ayrıca küçük bir BIOS boot bölümü gerekir; yeni başlayanlara önermiyorum.

**Boyut önerisi (pratik öneri, Handbook'un minimumu değil):** Masaüstü kullanım için kök bölüme en az 40–50 GiB ayır; tarayıcı ve masaüstü ortamı derlemeleri çok yer tutar. Tek bir `/` bölümü başlangıç için yeterlidir; ayrı `/home`, `/usr`, `/var` bölümleri yönetimi zorlaştırır. Swap ilk kurulum için zorunlu değildir, sonradan swap dosyası eklenebilir.

### 2.2 GParted'i aç

```bash
sudo gparted
```

Sağ üstteki disk listesinden hedefi **model ve kapasiteyle** seç.

#### Mint'i aynı diskte küçülteceksen

1. Mint'i **canlı USB'den** başlat. Çalışan Mint'in kök bölümü kullanımdayken küçültülmez.
2. GParted'de doğru diski seç, küçültülecek Mint bölümünün bağlı olmadığını doğrula.
3. Bölümü sağ tıkla → **Resize/Move**. Yalnızca bölümün **sonundan** Gentoo için boş alan bırak; başlangıç konumunu değiştirme.
4. Boş alanı **unallocated** bırak. **Create Partition Table** seçeneğini kullanma.

⚠️ Bu işlem de veri kaybına yol açabilir (hata, güç kesintisi). Önce yedek al. GParted işlemleri **Apply All Operations** düğmesine basana kadar sadece kuyruğa alır; uygulamadan önce kuyruğu baştan sona oku.

#### Boş, Gentoo'ya ayrılmış ikinci diski kullanacaksan

⚠️ **Create Partition Table**, seçili diskteki tüm bölüm tablosunu siler. Yalnızca içeriği silinebilir olan diskte kullan.

1. **Device → Create Partition Table** seç.
2. Mint UEFI açıldıysa `gpt`, Legacy açıldıysa `msdos` seç.
3. Onaylamadan önce üstteki disk modelini ve kapasitesini tekrar kontrol et.
4. Boş alanı sağ tıkla → **New**; dosya sistemi olarak **unformatted** seç.

**UEFI/GPT:** İlk bölüm yaklaşık **1 GiB** olsun. Sağ tıkla → **Manage Flags** → `esp` işaretle. İkinci bölüm kalan alanı kullansın; bu Gentoo'nun `/` kökü olacak.

**BIOS/MBR:** Kalan alanı kullanan tek bir Gentoo kök bölümü yeterli.

#### Mint ile yan yana UEFI kuracaksan

Mint'in mevcut ESP'sini kullanacağız; **yeni ESP oluşturma, mevcut ESP'yi biçimlendirme**. Mint bölümünü küçülttükten sonra oluşan boş alanda yalnızca `unformatted` bir Gentoo kök bölümü oluştur.

### 2.3 Uygula ve doğrula

⚠️ **Apply All Operations** kuyruğu diske yazar. Önce hedef diski, bölüm sayısını, boyutları ve ESP bayrağını tekrar kontrol et. Yanlış diskteysen uygulamadan GParted'den çık.

```bash
sudo lsblk -f
```

Gentoo kök bölümünü (ve UEFI'de ESP'yi) model, boyut ve bölüm adıyla eşleştir.

**Bu bölümün sonunda:** Gentoo için bölüm(ler) ayrılmış ve `unformatted` durumda olmalı. Mint ile yan yana kurulumda Mint'in kendi bölümlerine ve ESP'sine dokunulmamış olmalı.

---

## 3. Bölümleri biçimlendir ve bağla

> ⚠️ Bu bölümdeki `mkfs` komutları bölümün içeriğini siler. Yer tutucuları (`GENTOO_KOK_BOLUMU`, `ESP_BOLUMU`) gerçek **bölüm** yoluyla (`/dev/nvme0n1p4` gibi, diskin kendisiyle değil) değiştir.

### 3.1 Biçimlendirmeden önce son kontrol

```bash
sudo lsblk -o NAME,SIZE,TYPE,FSTYPE,LABEL,UUID,MOUNTPOINT,MODEL
```

Hedef bölümde `FSTYPE` doluysa veya bağlı görünüyorsa ve nedenini bilmiyorsan biçimlendirme; önce bölümü tanımla. Mint, yeni bölümleri otomatik bağlamış olabilir; bağlıysa önce dosya yöneticisinden güvenle çıkar veya `sudo umount /dev/GENTOO_KOK_BOLUMU` ile ayır.

### 3.2 Gentoo kök bölümünü ext4 yap

```bash
sudo mkfs.ext4 -L GENTOO_ROOT /dev/GENTOO_KOK_BOLUMU
```

Yalnızca Gentoo için yeni ayırdığın bölümde çalıştır. Mint'in kök bölümünü, kişisel veri bölümünü veya tüm diski hedefleme.

### 3.3 Yeni ESP'yi FAT32 yap (yalnızca yeni ESP ise)

Yalnızca **yeni oluşturduğun, Gentoo'ya ayırdığın** ESP için. Mint'in mevcut ESP'sini paylaşıyorsan bu komutu **çalıştırma**; Mint'in önyükleme dosyalarını silebilirsin. Legacy BIOS'ta ESP yoktur, bu adımı atla.

```bash
sudo mkfs.vfat -F 32 -n GENTOO_EFI /dev/ESP_BOLUMU
```

### 3.4 Kök bölümü `/mnt/gentoo` altına bağla

```bash
sudo mkdir -p /mnt/gentoo
sudo mount /dev/GENTOO_KOK_BOLUMU /mnt/gentoo
```

Bundan sonra Gentoo dosyaları `/mnt/gentoo` altında görünür; Mint'in kendi kökü ile karıştırma.

### 3.5 UEFI ise ESP'yi bağla

Legacy BIOS'ta bu alt bölümü atla.

```bash
sudo mkdir -p /mnt/gentoo/efi
sudo mount /dev/ESP_BOLUMU /mnt/gentoo/efi
```

Mint ile ortak ESP kullanıyorsan yalnızca **bağla**, biçimlendirme. ESP Mint tarafından `/boot/efi` veya `/media/...` altına zaten bağlıysa sorun değil; aynı bölüm ikinci bir yere de bağlanabilir.

### 3.6 Doğrula

```bash
findmnt /mnt/gentoo
findmnt /mnt/gentoo/efi      # yalnızca UEFI
sudo lsblk -f
```

Kök bölümde `ext4`, ESP'de `vfat` görünmeli. Mint ile ortak ESP'de mevcut UUID ve dosyalar korunmuş olmalı.

---

## 4. stage3'ü indir, doğrula ve aç

Stage3, Gentoo'nun başlangıç sistem dosyalarını içeren arşivdir. UEFI veya BIOS seçimi stage3'ü değiştirmez; önemli olan **AMD64 + OpenRC** hedefini seçmektir.

### 4.1 Doğru stage3 türü

| Kullanım | Stage3 |
| --- | --- |
| Masaüstü / dizüstü | `stage3-amd64-desktop-openrc` |
| Grafik masaüstü kurmayacak, yalın sistem | `stage3-amd64-openrc` |

Gentoo Handbook, grafik masaüstü hedefleyenlere adında `desktop` geçen stage3'ü önerir. Başlangıç için `systemd`, `nomultilib`, `hardened` ve `musl` türlerini seçme. Dosya adındaki tarih her hafta değişir; bu yüzden aşağıda adı elle yazmak yerine imzalı listeden okuyacağız.

### 4.2 İmzalı güncel listeyi indir

Önce hedefte yer olduğunu kontrol et (arşiv yaklaşık 1 GB'a yakın yer kaplar, sürüme göre değişir):

```bash
df -h /mnt/gentoo
```

Bu bölümdeki komutları **aynı terminal oturumunda** sırayla çalıştır (değişkenler oturuma bağlıdır). Masaüstü/dizüstü için:

```bash
BASE_URL=https://distfiles.gentoo.org/releases/amd64/autobuilds/current-stage3-amd64-desktop-openrc
LATEST_FILE=latest-stage3-amd64-desktop-openrc.txt
```

Grafik masaüstü kurmayacaksan yukarıdaki iki satır yerine şunları kullan:

```bash
BASE_URL=https://distfiles.gentoo.org/releases/amd64/autobuilds/current-stage3-amd64-openrc
LATEST_FILE=latest-stage3-amd64-openrc.txt
```

```bash
cd /mnt/gentoo
sudo wget -P /mnt/gentoo "$BASE_URL/$LATEST_FILE"
```

### 4.3 Gentoo imza anahtarını al

Bu komutları `sudo` **olmadan** çalıştır; aksi halde anahtar root'un anahtarlığına girer ve normal kullanıcıyla doğrulama başarısız olur.

```bash
gpg --keyserver hkps://keys.gentoo.org --recv-keys 13EBBDBEDE7A12775DFDB1BABB572E0E2D182910
gpg --fingerprint 13EBBDBEDE7A12775DFDB1BABB572E0E2D182910
```

Çıktıdaki **tam parmak izini** Gentoo'nun resmî [release imza sayfasındaki](https://www.gentoo.org/downloads/signatures/) *Automated Weekly Release Key* parmak iziyle karşılaştır (`13EB BDBE DE7A 1277 5DFD B1BA BB57 2E0E 2D18 2910`). Yalnızca kısa anahtar kimliğine bakmak yeterli değildir. Eşleşmiyorsa **dur**.

### 4.4 Listeyi doğrula ve arşiv adını al

```bash
gpg --verify "$LATEST_FILE"
```

`Good signature` görmelisin. GPG, anahtarın "güvenilir olmadığı" yönünde bir uyarı da verebilir; bu, parmak izini 4.3'te elle karşılaştırdığın için beklenen bir durumdur.

İmzalı listeden arşiv adını oku ve kontrol et:

```bash
STAGE=$(sed -n 's/^\(stage3-[^ ]*\.tar\.xz\) .*/\1/p' "$LATEST_FILE")
printf '%s\n' "$STAGE"
```

Çıktı **tek satır** olmalı ve masaüstü yolunda `stage3-amd64-desktop-openrc-...tar.xz`, yalın yolda `stage3-amd64-openrc-...tar.xz` ile başlamalı. Boşsa veya `systemd`/`nomultilib` içeriyorsa ilerleme; 4.2'deki `BASE_URL` ve `LATEST_FILE` değerlerini kontrol et.

### 4.5 Arşivi ve imzasını indir, doğrula

```bash
sudo wget -P /mnt/gentoo "$BASE_URL/$STAGE" "$BASE_URL/$STAGE.asc"
gpg --verify "$STAGE.asc" "$STAGE"
```

İkinci komut `Good signature` vermeli. Vermiyorsa veya hata alıyorsan arşivi **açma**; dosyaları silip yeniden indir ve tekrar doğrula.

**İsteğe bağlı ek kontrol (SHA256).** `.sha256` dosyası PGP ile imzalı düz metindir (her stage3 için bulunmayabilir). İçeriğini `gpg --verify` ile çıkaramazsın; `gpg --decrypt` kullanılır. Çıktıyı ev dizinine yaz (`/mnt/gentoo` root'a aittir, orada `sudo`'suz yazamazsın):

```bash
sudo wget -P /mnt/gentoo "$BASE_URL/$STAGE.sha256"
gpg --decrypt "$STAGE.sha256" > ~/stage3.sha256.verified
cd /mnt/gentoo && sha256sum --check ~/stage3.sha256.verified
```

`gpg --decrypt` çıktısında yine `Good signature` görmelisin; `sha256sum` arşiv adının yanında `OK` demeli. `sha256sum` dosya biçiminden şikayet ederse `sha256sum "$STAGE"` çıktısını `~/stage3.sha256.verified` içindeki değerle gözle karşılaştır. `.asc` doğrulaması zaten geçtiyse bu adım ek güvencedir, zorunlu değildir.

### 4.6 Arşivi Gentoo köküne aç

> ⚠️ `tar` dosyaları `/mnt/gentoo` altına yazar. Önce `/mnt/gentoo`'nun Gentoo kök bölümü olduğundan (`findmnt /mnt/gentoo`) emin ol.

```bash
sudo tar xpvf "/mnt/gentoo/$STAGE" --xattrs-include='*.*' --numeric-owner -C /mnt/gentoo
```

`x` açar, `p` izinleri korur, `v` açılan dosyaları gösterir, `f` arşiv dosyasını belirtir. `--xattrs-include='*.*'` genişletilmiş öznitelikleri, `--numeric-owner` dosya sahiplerini sayısal UID/GID olarak korur.

```bash
ls -ld /mnt/gentoo/etc /mnt/gentoo/usr /mnt/gentoo/var
```

Üç dizin de listelenmeli. İndirdiğin `.tar.xz` ve imza dosyalarını kurulum bitene kadar silme.

---

## 5. `make.conf` temel ayarları

Stage3'ün içindeki `make.conf` çoğu durumda iyi başlangıç değerleri içerir. Dosyayı baştan yazma; mevcut satırları oku ve aynı değişkeni ikinci kez tanımlama.

### 5.1 Mevcut ayarları gör

```bash
sudo grep -nE '^(COMMON_FLAGS|CFLAGS|CXXFLAGS|MAKEOPTS|USE|VIDEO_CARDS|ACCEPT_LICENSE)=' /mnt/gentoo/etc/portage/make.conf
```

Çıkmayan değişkenler dosyada tanımlı değildir; bu tek başına hata değildir.

### 5.2 Derleyici ayarları

Dosyayı aç:

```bash
sudo nano /mnt/gentoo/etc/portage/make.conf
```

Bu, Mint'in değil **yeni Gentoo'nun** dosyasıdır. `COMMON_FLAGS`, `CFLAGS`, `CXXFLAGS` zaten tanımlıysa dokunma; Handbook, stage3'teki varsayılanların yeterli olduğunu söyler. Hiç tanımlı değillerse ve Gentoo'yu **aynı bilgisayarda** kullanacaksan şu örneği ekleyebilirsin:

```bash
COMMON_FLAGS="-march=native -O2"
CFLAGS="${COMMON_FLAGS}"
CXXFLAGS="${COMMON_FLAGS}"
```

`-march=native` derlemeyi bu işlemciye göre yapar; Gentoo'yu sonradan farklı bir işlemcili makineye taşıyacaksan kullanma. `-O3` veya deneysel bayraklar ekleme.

### 5.3 `MAKEOPTS`

`MAKEOPTS`, tek paket derlenirken aynı anda kaç iş çalışacağını belirler. İş parçacığı sayısını gör:

```bash
nproc
```

Handbook'un önerisi: iş sayısı, **CPU iş parçacığı sayısı ile RAM'in her 2 GiB'si başına bir iş** sayısından **küçük olanı** olmalı. Örnek: 8 iş parçacığı + 8 GiB RAM → 4 iş; 4 iş parçacığı + 16 GiB RAM → 4 iş. Çok yüksek paralellik, az RAM'de derleyiciyi bellek yetersizliğinden durdurabilir. Örneğin 4 iş için:

```bash
MAKEOPTS="-j4"
```

RAM azsa `-j1` veya `-j2` ile başla.

### 5.4 `USE`, `VIDEO_CARDS`, `ACCEPT_LICENSE`

- **`USE`:** Başlangıçta global `USE` satırı ekleme; aktif profil kendi varsayılanlarını getirir. Tek istisna 9. bölümdeki `dist-kernel`.
- **`VIDEO_CARDS`:** Grafik sürücüsü kurulumu bu rehberin kapsamı dışındadır; ekran kartına göre sonradan, `lspci` çıktısına bakarak ayarlanır. Şimdi tahmin ederek yazma.
- **`ACCEPT_LICENSE`:** Ekleme. Özellikle `ACCEPT_LICENSE="*"` tüm lisansları kabul eder ve gerekmez. Bir paket lisans yüzünden durursa Portage'ın gösterdiği lisansı inceleyip yalnızca o paket için izin ver.

### 5.5 Kaydet ve kontrol et

Nano'da `Ctrl+O`, Enter, `Ctrl+X`. Sonra 5.1'deki `grep` komutunu tekrar çalıştır; her değişken en fazla bir kez tanımlı olmalı.

---

## 6. Mint'ten Gentoo chroot'una geç

Bu bölümün 6.1–6.5 adımları Mint terminalinde çalışır. Amaç, Gentoo kök dizinine DNS bilgisini ve çekirdek arayüzlerini (`/proc`, `/sys`, `/dev`, `/run`) geçici olarak bağlamaktır. Chroot içindeki Gentoo araçları **Mint'in çalışan çekirdeğini** kullanır; bu Mint'in çekirdeğini değiştirmez.

### 6.1 DNS bilgisini kopyala

```bash
sudo cp --dereference /etc/resolv.conf /mnt/gentoo/etc/
```

Mint'te `/etc/resolv.conf` genellikle bir sembolik bağlantıdır; `--dereference` hedef dosyanın içeriğini kopyalar. İçinde `nameserver 127.0.0.53` görebilirsin; chroot Mint'in ağ ortamını paylaştığı için çalışır. Gentoo'yu asıl açtığında NetworkManager veya dhcpcd bu dosyayı kendisi yeniden yazar.

### 6.2 Bağlama dizinlerini hazırla

```bash
sudo mkdir -p /mnt/gentoo/proc /mnt/gentoo/sys /mnt/gentoo/dev /mnt/gentoo/run
```

### 6.3 `/dev/shm` sembolik bağlantı mı?

```bash
if [ -L /dev/shm ]; then echo "/dev/shm sembolik bağlantı"; else echo "/dev/shm sembolik bağlantı değil"; fi
```

Mint'te bu yol genellikle gerçek bir tmpfs'tir. Çıktı **"sembolik bağlantı değil"** ise 6.4'e geç.

Yalnızca "sembolik bağlantı" çıktıysa hedefine bak:

```bash
readlink /dev/shm
```

Hedef `/run/shm` ise (Handbook'un uyardığı durum) aşağıdakileri uygula. Bu işlem çalışan Mint oturumunun geçici `/dev/shm` alanını değiştirir ve yeniden başlatmada sıfırlanır:

```bash
sudo rm /dev/shm
sudo mkdir /dev/shm
sudo mount --types tmpfs --options nosuid,nodev,noexec shm /dev/shm
sudo chmod 1777 /dev/shm /run/shm
```

### 6.4 UEFI ise `efivarfs`'i kontrol et

Yalnızca Mint **UEFI açıldıysa**. Legacy oturumda bu alt bölümü atla.

```bash
findmnt /sys/firmware/efi/efivars
```

Çıktı boşsa:

```bash
sudo mount -t efivarfs efivarfs /sys/firmware/efi/efivars
```

Aşağıda `/sys` ağacını `--rbind` ile bağladığımız için `efivarfs` de chroot'a taşınır. `/sys/firmware/efi` dizini hiç yoksa Mint'i UEFI modunda yeniden başlat.

### 6.5 Dosya sistemlerini bağla

```bash
sudo mount --types proc /proc /mnt/gentoo/proc
sudo mount --rbind /sys /mnt/gentoo/sys
sudo mount --make-rslave /mnt/gentoo/sys
sudo mount --rbind /dev /mnt/gentoo/dev
sudo mount --make-rslave /mnt/gentoo/dev
sudo mount --bind /run /mnt/gentoo/run
sudo mount --make-slave /mnt/gentoo/run
```

`--make-rslave` / `--make-slave`, alt bağlamaların Mint tarafına geri yayılmasını engeller; chroot'tan çıkarken sökmeyi güvenli yapar. Kontrol:

```bash
findmnt -R /mnt/gentoo
findmnt /mnt/gentoo/sys/firmware/efi/efivars     # yalnızca UEFI; FSTYPE efivarfs olmalı
```

### 6.6 Chroot'a gir

```bash
sudo chroot /mnt/gentoo /bin/env -i TERM="$TERM" /bin/bash
```

`env -i` Mint'ten gelen gereksiz ortam değişkenlerini temizler. Bundan sonra komut satırı Gentoo'nun içindedir; **bundan sonraki komutlarda `sudo` kullanma**.

```bash
source /etc/profile
export PS1="(chroot) ${PS1}"
```

İstem `(chroot)` ile başlamalı. Bu işaret, komutları yanlışlıkla Mint üzerinde çalıştırmanı önler.

---

## 7. Portage deposu, mirror ve profil

Bu bölümden itibaren komutlar **chroot içinde, root olarak** çalışır (`sudo` yok).

### 7.1 Saati kontrol et ve depoyu indir

```bash
date
emerge-webrsync
```

Saat belirgin biçimde yanlışsa önce Mint'te düzelt; yanlış zaman imza ve TLS kontrollerini bozar. `emerge-webrsync`, Gentoo ebuild deposunun imzalı günlük anlık görüntüsünü `/var/db/repos/gentoo` altına kurar. İlk çalıştırmada dizinin henüz olmadığına dair bilgi mesajı görebilirsin; normaldir. İşlem bitene kadar terminali kapatma.

### 7.2 Mirror seçimi (isteğe bağlı)

Varsayılan mirror çalışıyorsa bu adımı atlayabilirsin. Önce `GENTOO_MIRRORS` zaten tanımlı mı bak:

```bash
grep -n '^GENTOO_MIRRORS=' /etc/portage/make.conf
```

Satır varsa aynı değişkeni ikinci kez ekleme. Çıktı boşsa ve hızlı bir mirror seçmek istiyorsan:

```bash
emerge --ask --verbose --oneshot app-portage/mirrorselect
mirrorselect -i -o >> /etc/portage/make.conf
```

`--oneshot`, aracı `@world` listesine eklemeden kurar. `mirrorselect` etkileşimli listeden seçtiğin mirror'ları `GENTOO_MIRRORS` olarak dosyanın sonuna ekler. Onay ekranındaki paket planını okumadan `Yes` deme.

### 7.3 Gentoo haberleri

```bash
eselect news list
eselect news read
```

Haberler profil değişikliği veya elle yapılması gereken işlemler hakkında önemli bilgi içerebilir.

### 7.4 Profili doğrula

```bash
eselect profile list
```

Etkin profil `*` ile işaretlidir. Masaüstü OpenRC stage3 seçtiysen adında `desktop` geçen, **`systemd` geçmeyen** profil seçili olmalı. Genel OpenRC stage3'te temel `amd64` profili kalır. Çıktıdaki numaralar sürüme göre değişir; örnekleri körlemesine kopyalama. Profil değiştirmen gerekiyorsa **kendi çıktındaki** doğru satırın numarasıyla:

```bash
eselect profile set NUMARA
```

Emin değilsen profili değiştirme. Profil değiştirmek çok sayıda paketin yeniden derlenmesine yol açabilir.

### 7.5 `@world` güncellemesi

Handbook'a göre isteğe bağlıdır; profil değiştirdiysen veya USE ayarı yaptıysan gerekir. Önce planı gör:

```bash
emerge --pretend --verbose --update --deep --changed-use @world
```

Uzun bir derleme listesi, çözümleme hatası veya anlamadığın bir değişiklik varsa **dur** ve çıktıyı sakla. Plan makulse:

```bash
emerge --ask --verbose --update --deep --changed-use @world
```

Bu işlem saatler sürebilir. Güç bağlantısını koru, çalışırken ikinci bir `emerge` başlatma. Hata alırsan hata metnini aynen kaydet; `--force` veya `--nodeps` ile geçmeye çalışma.

### 7.6 CPU_FLAGS (isteğe bağlı)

Handbook, derleme optimizasyonları için `cpuid2cpuflags` kullanımını önerir:

```bash
emerge --ask --oneshot app-portage/cpuid2cpuflags
test -f /etc/portage/package.use && echo "package.use bir DOSYA: satırı onun sonuna ekle" || mkdir -p /etc/portage/package.use
```

`package.use` bir dizinse (veya henüz yoksa) devam et:

```bash
echo "*/* $(cpuid2cpuflags)" > /etc/portage/package.use/00cpu-flags
```

`package.use` bir **dosyaysa** son komutu çalıştırma; `cpuid2cpuflags` çıktısını `*/*` ile başlayan tek satır olarak o dosyanın sonuna ekle.

---

## 8. Saat dilimi ve Türkçe locale

### 8.1 Saat dilimi

```bash
ls -l /usr/share/zoneinfo/Europe/Istanbul
ln -sf ../usr/share/zoneinfo/Europe/Istanbul /etc/localtime
date
```

Bu OpenRC için geçerli yöntemdir; systemd'ye ait `timedatectl` kullanma.

### 8.2 Locale üret

```bash
grep -F 'tr_TR.UTF-8 UTF-8' /usr/share/i18n/SUPPORTED
nano /etc/locale.gen
```

`tr_TR.UTF-8 UTF-8` satırının başındaki `#` işaretini kaldır; yoksa dosyanın sonuna ekle. İstersen bir yedek olarak `en_US.UTF-8 UTF-8` satırını da aç. Kaydedip çık, sonra:

```bash
locale-gen
locale -a
```

Listede `tr_TR.utf8` (veya `tr_TR.UTF-8`) görünmeli.

### 8.3 Türkçe locale'i varsayılan yap

```bash
eselect locale list
eselect locale set tr_TR.utf8
```

İsimle seçim çalışmazsa `list` çıktısında `tr_TR.utf8` satırının numarasını bulup `eselect locale set NUMARA` kullan. Sonra ortamı yenile:

```bash
env-update
source /etc/profile
export PS1="(chroot) ${PS1}"
locale
```

Çıktıda `LANG=tr_TR.UTF-8` görünmeli. Locale **klavye düzenini seçmez**; klavye 10. bölümde (konsol) ve masaüstü kurulduktan sonra (grafik ortam) ayrıca ayarlanır.

---

## 9. Çekirdeği kur

Ana yol, Gentoo'nun önceden derlenmiş dağıtım çekirdeği `sys-kernel/gentoo-kernel-bin`'dir; ilk kurulumda en az elle yapılandırma gerektiren seçenektir.

### 9.1 `/boot` alanı

```bash
df -h /boot
```

Bu rehber ayrı `/boot` bölümü oluşturmaz; `/boot`, Gentoo kök bölümünün içindedir. UEFI'de ESP `/efi` altındadır.

### 9.2 Dağıtım çekirdeği için ayarlar

**UEFI kullanıyorsan GRUB platformunu şimdi ayarla.** Bir sonraki adımda `installkernel` paketine `grub` desteği ekleyeceğiz; bu, GRUB'un kurulumunu tetikleyebilir. GRUB'un daha en başta doğru platformla kurulması için `GRUB_PLATFORMS`'u önceden tanımla (Legacy BIOS'ta atla):

```bash
grep -n '^GRUB_PLATFORMS=' /etc/portage/make.conf || echo 'GRUB_PLATFORMS="efi-64"' >> /etc/portage/make.conf
grep -n '^GRUB_PLATFORMS=' /etc/portage/make.conf
```

İkinci komut tek bir `GRUB_PLATFORMS="efi-64"` satırı göstermeli. Başka bir değer görüyorsan satırı `nano /etc/portage/make.conf` ile `"efi-64"` olacak şekilde düzelt.

**`dist-kernel` USE bayrağını aç.** Handbook, dağıtım çekirdeği kullanırken bu bayrağın `make.conf`'ta açılmasını önerir. Önce etkin bir `USE=` satırı var mı bak:

```bash
grep -n '^USE=' /etc/portage/make.conf
```

Çıktı **boşsa**:

```bash
echo 'USE="dist-kernel"' >> /etc/portage/make.conf
```

Zaten bir `USE=` satırı varsa yenisini ekleme; `nano /etc/portage/make.conf` ile `dist-kernel` sözcüğünü mevcut tırnakların içine ekle.

**`installkernel` için Dracut ve GRUB desteği:**

```bash
test -f /etc/portage/package.use && echo "package.use bir DOSYA: alt dosya oluşturma, satırı onun sonuna ekle" || mkdir -p /etc/portage/package.use
```

`package.use` bir dizinse (veya henüz yoksa) devam et:

```bash
echo 'sys-kernel/installkernel dracut grub' > /etc/portage/package.use/installkernel
```

Bu, kernel kurulumunda initramfs'i Dracut ile üretmeyi ve GRUB yapılandırmasını güncellemeyi etkinleştirir.

### 9.3 Planı incele ve kur

```bash
emerge --pretend --verbose sys-kernel/installkernel sys-kernel/gentoo-kernel-bin
```

Planı oku; hata varsa kurmadan önce 9.2'deki ayarları düzelt. Uygunsa:

```bash
emerge --ask --verbose sys-kernel/installkernel sys-kernel/gentoo-kernel-bin
ls -lh /boot
```

`/boot` altında `vmlinuz...` ve `initramfs...` benzeri dosyalar görmelisin. **Chroot içinde `uname -r` hâlâ Mint'in çekirdeğini gösterir**; Gentoo çekirdeğinin kurulduğunun kanıtı değildir.

### 9.4 Firmware

Birçok Wi-Fi kartı ve GPU, çekirdek modülünün yanında firmware dosyası ister. Önce planı gör:

```bash
emerge --pretend --verbose sys-kernel/linux-firmware
```

Lisansı inceleyip kabul ediyorsan:

```bash
emerge --ask --verbose sys-kernel/linux-firmware
```

Portage lisans engeli gösterirse `ACCEPT_LICENSE="*"` ile genel izin verme; yalnızca gösterilen lisansı ve ihtiyacını incele. Firmware gerektiren Wi-Fi/GPU donanımın varsa bu paketi kurmadan yeniden başlatma.

### 9.5 Çekirdek yöntemleri (kısa karşılaştırma)

- **`gentoo-kernel-bin`** (bu rehber): Önceden derlenmiş dağıtım çekirdeği; en az emek.
- **`gentoo-kernel`:** Aynı yöntem, ama çekirdek yerelde derlenir; uzun sürebilir.
- **`genkernel`:** Çekirdek ve initramfs'i otomatik derler; Gentoo Wiki'de bakımının yapılmadığı belirtilmiştir, yeni kurulum için önermiyorum.
- **`gentoo-sources` + elle yapılandırma:** En fazla kontrol; ilk kurulum için gerekmez.

---

## 10. fstab, OpenRC, hostname, ağ ve root parolası

Komutlar chroot içinde, root olarak çalışır. Amaç, Gentoo'nun açılışta doğru dosya sistemlerini bağlaması ve ağ hizmetini OpenRC ile başlatmasıdır. **Chroot içinde `rc-service ... start` çalıştırma**; servisleri Gentoo'ya ilk açılıştan sonra kontrol edeceğiz.

### 10.1 UUID'leri bul

```bash
blkid
```

Gentoo kök bölümünün (ve UEFI'de ESP'nin) `UUID` değerlerini not et. Mint'in kök bölümüyle karıştırma. `fstab`'ta, değişebilen `/dev/sda` gibi adlar yerine `UUID=` kullanacağız.

### 10.2 `/etc/fstab`

```bash
nano /etc/fstab
```

Stage3'ün örnek satırlarını yorumla veya sil; yalnızca kendi düzenine uyan satırları bırak. Yer tutucuları gerçek UUID'lerle değiştir.

Kök bölüm (her kurulumda):

```text
UUID=KOK_UUID  /  ext4  defaults,noatime  0 1
```

UEFI'de ESP (BIOS'ta ekleme):

```text
UUID=ESP_UUID  /efi  vfat  umask=0077,tz=UTC  0 2
```

Yeni bir swap bölümü oluşturduysan (zorunlu değil):

```text
UUID=SWAP_UUID  none  swap  sw  0 0
```

Sözdizimini denetle:

```bash
findmnt --verify --verbose
```

Hata varsa yeniden başlatma; yanlış UUID, bağlama noktası veya dosya sistemi türünü düzelt. ⚠️ `fstab` yanlışsa Gentoo açılışta kök veya ESP'yi bağlayamayabilir.

### 10.3 FAT dosya sistemi araçları (UEFI için)

ESP satırının son alanı `2`, yani açılışta `fsck` çalışır. Gentoo'da `fsck.vfat` yoksa OpenRC dosya sistemi denetiminde hata verip acil kabuğa düşebilir. Kontrol et:

```bash
command -v fsck.vfat || emerge --ask sys-fs/dosfstools
```

Komut bir yol yazdırırsa araç zaten kuruludur; hiçbir şey kurulmaz.

### 10.4 OpenRC ayarlarını gözden geçir

```bash
nano /etc/rc.conf
nano /etc/conf.d/hwclock
```

`rc.conf` servis davranışını belirler; ne yaptığını bilmediğin satırlara dokunma. `hwclock`'ta donanım saati varsayılan olarak UTC kabul edilir; yalnızca aynı bilgisayarda donanım saatini **yerel saate** ayarlayan başka bir işletim sistemin varsa `clock="local"` yap.

**Konsol klavyesi.** Metin konsolunda (masaüstü kurulmadan önce) Türkçe Q klavye için:

```bash
nano /etc/conf.d/keymaps
```

Dosyada `keymap="trq"` olacak şekilde ayarla (Türkçe F klavye için `trf`). Harita adını doğrulamak için:

```bash
find /usr/share/keymaps -name 'tr*'
```

Masaüstü ortamının klavye ayarı kurulumdan sonra ayrıca yapılır.

Masaüstü stage3 kullandıysan makine kimliğini oluştur:

```bash
dbus-uuidgen --ensure=/etc/machine-id
```

### 10.5 Hostname

OpenRC'nin klasik yolu `/etc/conf.d/hostname`'dir. `gentoo` yerine istediğin kısa adı yaz:

```bash
nano /etc/conf.d/hostname
```

```text
hostname="gentoo"
```

Yerel çözümleme için `/etc/hosts` içindeki `localhost` satırlarını koru ve hostname'ini ekle:

```bash
nano /etc/hosts
```

```text
127.0.0.1   gentoo localhost
::1         gentoo localhost
```

İlk açılıştan sonra `hostname` komutunun beklediğin adı yazdığını kontrol et. Systemd'ye ait `hostnamectl` bu kurulumda kullanılmaz.

### 10.6 Ağ: tek bir yöntem seç

Aynı arayüzü iki ağ yöneticisine birden verme. NetworkManager **veya** dhcpcd seç.

#### Seçenek A: NetworkManager (Wi-Fi veya masaüstü için önerilir)

```bash
emerge --pretend --verbose net-misc/networkmanager
emerge --ask --verbose net-misc/networkmanager
rc-update add NetworkManager default
```

`rc-update add`, servisi Gentoo'nun sonraki açılışında başlatılacaklara ekler; chroot içinde Mint'in ağ hizmetini etkilemez. Masaüstü olmayan (yalın) profil seçtiysen Wi-Fi için Handbook, `/etc/portage/package.use` altına şu satırı eklemeyi önerir:

```text
net-wireless/wpa_supplicant dbus
```

Wi-Fi ağına ilk açılıştan sonra bağlanırsın. Terminalden bağlanmak için `nmcli` kullanılır.

#### Seçenek B: dhcpcd (yalnızca kablolu + DHCP)

```bash
emerge --pretend --verbose net-misc/dhcpcd
emerge --ask --verbose net-misc/dhcpcd
rc-update add dhcpcd default
```

Statik IP, köprü veya VLAN gerekiyorsa Handbook'un OpenRC ağ yapılandırma bölümüne bak; arayüz adlarını Mint'ten tahmin ederek kopyalama.

### 10.7 Sistem günlükçüsü ve cron (isteğe bağlı, önerilir)

Handbook araç kurulumu bölümünde bir sistem günlükçüsü ve cron önerir. İstersen:

```bash
emerge --ask app-admin/sysklogd sys-process/cronie
rc-update add sysklogd default
rc-update add cronie default
```

Bunlar açılış için zorunlu değildir; atlayabilirsin.

### 10.8 Root parolası

```bash
passwd
```

Parolayı kendi terminalinde yaz. Günlük kullanımda ayrı normal kullanıcı kullanacağız (12.5).

---

## 11. GRUB önyükleyicisi

Komutlar chroot içinde, root olarak çalışır. UEFI veya BIOS dalından, Mint'i **başlattığın moda** uygun olanı seç.

> **Secure Boot:** Bu rehber imzalı GRUB zinciri hazırlamaz. Firmware'de Secure Boot açıksa standart GRUB'un açılacağını varsayma; imzalama/anahtar kaydı için Handbook'u ayrıca izle veya Secure Boot'u kapatma kararını kendin ver.

### 11.1 Çekirdeğin yerinde olduğunu doğrula

```bash
ls -lh /boot
```

`vmlinuz...` ve `initramfs...` dosyaları görünmeli. Yoksa GRUB'a geçme; 9. bölüme dön.

### 11.2 GRUB paketini kur

UEFI'de `GRUB_PLATFORMS="efi-64"` ayarının 9.2'de yapıldığını doğrula:

```bash
grep -n '^GRUB_PLATFORMS=' /etc/portage/make.conf
```

Planı gör (UEFI'de çıktıdaki `GRUB_PLATFORMS` içinde `efi-64` bulunmalı):

```bash
emerge --pretend --verbose sys-boot/grub
```

Uygunsa kur:

```bash
emerge --ask --verbose sys-boot/grub
```

GRUB daha önce (örneğin `installkernel` bağımlılığı olarak) **yanlış platformla** kurulduysa, `GRUB_PLATFORMS` düzeltildikten sonra yeniden yapılandır:

```bash
emerge --ask --update --newuse --verbose sys-boot/grub
```

### 11.3 UEFI

ESP'nin doğru yerde bağlı olduğunu doğrula:

```bash
findmnt /efi
```

Çıktıda ESP bölümü ve `vfat` türü görünmeli. Boşsa veya başka bir bölümü gösteriyorsa GRUB'u kurma; ESP bağlı değilken kurulum EFI dosyalarını yanlışlıkla kök dosya sisteminin boş `/efi` dizinine yazar.

`grub-install` UEFI açılış kaydını oluştururken `efibootmgr` kullanır; yoksa kur:

```bash
command -v efibootmgr || emerge --ask sys-boot/efibootmgr
```

Sonra GRUB'u kur:

```bash
grub-install --efi-directory=/efi
```

Başarılı çıktıda `Installing for x86_64-efi platform.` ve `Installation finished. No error reported.` benzeri satırlar görürsün. Mint'in ESP'sini paylaşıyorsan **biçimlendirme**; farklı işletim sistemlerinin EFI dosyaları aynı ESP'de ayrı dizinlerde durur.

Komut `EFI variables are not supported on this system` derse Mint oturumu Legacy açılmış veya `efivarfs` chroot'a aktarılmamıştır: 1.3'ü ve 6.4–6.5'i kontrol et; gerekirse Mint'i UEFI modunda yeniden başlatıp chroot'a yeniden gir. `--removable` seçeneğini gelişigüzel ekleme.

### 11.4 BIOS/Legacy

`BOOT_DISK` yer tutucusunu `lsblk` ile doğruladığın **tüm disk** aygıtıyla (`/dev/sdb` gibi, bölüm numarasız) değiştir.

> ⚠️ `grub-install` diskin önyükleme alanına yazar. Aynı diskte Mint varsa Mint'in mevcut GRUB'u değişebilir; Mint'in bölümleri silinmez ama açılışta görülen menü değişebilir.

```bash
grub-install --target=i386-pc /dev/BOOT_DISK
```

### 11.5 GRUB menüsünü üret

```bash
grub-mkconfig -o /boot/grub/grub.cfg
```

Çıktıda en az bir `Found linux image` ve `Found initrd image` satırı görmelisin. Çekirdek bulunmuyorsa yeniden başlatma; `/boot` içeriğini ve 9. bölümü kontrol et.

### 11.6 Mint ile çift açılış için `os-prober` (isteğe bağlı)

Mint'in GRUB menüsünde otomatik görünmesi garanti değildir; firmware açılış menüsünden Mint girişini de seçebilirsin. Menüde de görmek istersen:

```bash
emerge --ask --verbose sys-boot/os-prober
```

`os-prober`, GRUB'da **varsayılan olarak kapalıdır**; kurmak tek başına yetmez. Etkinleştir:

```bash
grep -n 'GRUB_DISABLE_OS_PROBER' /etc/default/grub 2>/dev/null
echo 'GRUB_DISABLE_OS_PROBER=false' >> /etc/default/grub
```

İlk komut zaten bir `GRUB_DISABLE_OS_PROBER` satırı gösteriyorsa ikinci komutu çalıştırma; mevcut satırı `nano /etc/default/grub` ile `false` yap (başında `#` varsa kaldır). Sonra menüyü yeniden üret:

```bash
grub-mkconfig -o /boot/grub/grub.cfg
```

Çıktıda Mint/Ubuntu'nun bulunduğuna dair bir satır görmelisin. Bulunmazsa Mint girişini firmware menüsünden seç; Mint'in önyükleme kaydını silmeye veya ESP'yi biçimlendirmeye çalışma.

**Bu bölümün sonunda:** GRUB kurulu, firmware moduna uygun şekilde diske/ESP'ye yazılmış ve `/boot/grub/grub.cfg` üretilmiş olmalı. Henüz yeniden başlatma.

---

## 12. Chroot'tan çık, yeniden başlat, ilk açılış ve sorun giderme

### 12.1 Chroot'tan çık

```bash
exit
cd /
```

Komut satırı Mint'e dönmeli. Chroot'tan çıkmadan sökme komutlarını çalıştırma.

### 12.2 Geçici bağlamaları kaldır

```bash
sudo umount -l /mnt/gentoo/dev{/shm,/pts,}
sudo umount -R /mnt/gentoo
findmnt -R /mnt/gentoo
```

Birinci komut `/dev` altındaki iç içe bağlamaları, ikincisi kalan her şeyi (`/proc`, `/sys`, `/run`, UEFI'de `/efi`, kök) kaldırır. Son komutun çıktısı **boş** olmalı. Hâlâ bir bağlama görünüyorsa hangi yolun kaldığını anlamadan yeniden başlatma.

### 12.3 Yeniden başlat

```bash
sudo reboot
```

Mint'i canlı USB'den çalıştırdıysan firmware ekranında USB'yi çıkar. Diskte kurulu Mint'ten çalıştıysan firmware Boot Menu'sünden Gentoo girişini seç (UEFI) veya Gentoo GRUB'un kurulduğu diski seç (BIOS).

### 12.4 İlk açılışta kontrol et

GRUB menüsünde Gentoo girişini seç. Metin konsolunda `login:` görmen normaldir; bu rehber masaüstü kurmaz. `root` ve 10.8'de belirlediğin parolayla gir (parola yazarken ekranda karakter görünmez).

```bash
findmnt /
uname -r
rc-status
ip -brief address
getent hosts gentoo.org
hostname
```

- `findmnt /`: kaynak Gentoo kök bölümün olmalı (Mint'inki değil).
- `uname -r`: artık Mint'in değil, Gentoo'ya kurduğun çekirdeği göstermeli.
- `rc-status`: çalışan servisler; seçtiğin ağ servisi (`NetworkManager` veya `dhcpcd`) `started` olmalı. Gerekirse `rc-service NetworkManager status` veya `rc-service dhcpcd status`.
- `ip -brief address`: kablolu/kablosuz arayüzün bir IP almış olmalı.
- `getent hosts gentoo.org`: DNS çalışıyorsa IP adresi döner.
- `hostname`: 10.5'te yazdığın adı göstermeli.

### 12.5 Günlük kullanım için normal kullanıcı

`KULLANICI_ADIN` yerine küçük harfli, boşluksuz, Türkçe karakter içermeyen bir ad yaz:

```bash
useradd -m -G users,wheel,audio,video -s /bin/bash KULLANICI_ADIN
passwd KULLANICI_ADIN
```

Root oturumundan çıkıp bu kullanıcıyla giriş yap. Yönetim gerektiğinde `su -` ile root'a geçebilirsin. `sudo` istersen:

```bash
emerge --ask app-admin/sudo
visudo
```

`visudo` içinde `wheel` grubuna izin veren satırın başındaki `#` işaretini kaldır.

### 12.6 İlk açılış sorun giderme

- **Bilgisayar doğrudan Mint'e açıldı:** UEFI'de firmware Boot Menu'sünden Gentoo girişini seç; BIOS'ta Gentoo GRUB'un kurulduğu diski seç. Kurulum sırasındaki modun (UEFI/BIOS) açılışta kullanılan modla aynı olduğunu doğrula.
- **UEFI'de Gentoo girişi yok:** Mint'i UEFI modunda aç, 6.4'teki `efivarfs` durumunu ve 11.3'teki `/efi` bağlamasını kontrol et; `grub-install` çıktısındaki hatayı çözmeden yeniden deneme.
- **GRUB açılıyor ama Gentoo menüde yok:** Mint'ten tekrar chroot'a gir (3.4–3.5 ile kökü ve ESP'yi bağla, ardından 6.2–6.6), `/boot` altında çekirdek ve initramfs'in olduğunu doğrula, sonra 11.5'i tekrarla. **Bölümleri yeniden biçimlendirme.**
- **`grub-mkconfig` çekirdek bulmuyor:** 9.3'te çekirdek ve initramfs'in gerçekten `/boot` altına kurulduğunu doğrula.
- **Mint GRUB menüsünde görünmüyor:** 11.6'daki `GRUB_DISABLE_OS_PROBER=false` satırının etkin olduğunu ve `os-prober`'ın kurulu olduğunu kontrol et; yine görünmüyorsa Mint'i firmware menüsünden seç.
- **Açılışta kök dosya sistemi bağlanmıyor veya acil kabuğa düşüyor:** `/etc/fstab` UUID'lerini `blkid` çıktısıyla karşılaştır. ESP için `fsck.vfat` eksik olabilir (10.3). Mint'ten chroot'a girip `findmnt --verify --verbose` çalıştır.
- **Ağ çalışmıyor:** Yalnızca **bir** ağ servisinin (`NetworkManager` veya `dhcpcd`) etkin olduğunu doğrula; `ip -brief address` IP gösteriyor mu bak. Wi-Fi için doğru parola ve gerekli firmware paketinin kurulu olduğundan emin ol.
- **Secure Boot "güvenlik ihlali" gösteriyor:** Standart GRUB firmware'in güvendiği anahtarla imzalı değildir. Bölümleri veya ESP'yi silme; Handbook'taki Secure Boot imzalama adımlarını izle veya Secure Boot'u kapat.

Bu noktada Gentoo temel sistemi çalışır durumda olmalı. Masaüstü ortamı, grafik sürücüsü, oturum yöneticisi, ses, yazıcı ve Bluetooth ayrı yapılandırma konularıdır ve Gentoo'nun temel açılışından sonra ele alınır.

---

## Kaynaklar

- Gentoo Handbook, AMD64 kurulumu: <https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation>
  - Stage dosyası: <https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Stage>
  - Temel sistem (Portage, profil, chroot): <https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Base>
  - Çekirdek: <https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Kernel>
  - Sistem yapılandırması (fstab, hostname, ağ): <https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/System>
  - Önyükleyici: <https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Bootloader>
  - Kurulumu sonlandırma: <https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Finalizing>
- Gentoo Wiki, Gentoo dışı ortamdan kurulum: <https://wiki.gentoo.org/wiki/Installation_alternatives>
- Gentoo Wiki, GRUB: <https://wiki.gentoo.org/wiki/GRUB>
- Gentoo Wiki, `make.conf`: <https://wiki.gentoo.org/wiki//etc/portage/make.conf>
- Gentoo release imza anahtarları: <https://www.gentoo.org/downloads/signatures/>
- Güncel stage3 dizinleri: <https://distfiles.gentoo.org/releases/amd64/autobuilds/>
- GParted Kullanım Kılavuzu: <https://gparted.org/display-doc.php?name=help-manual>

## Lisans ve atıf

Bu belge, Gentoo Handbook ve Gentoo Wiki içeriğinden **uyarlanmıştır** (© Gentoo Authors) ve bu içerik [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/) lisansı altındadır. Bu nedenle bu rehber de **aynı lisansla (CC BY-SA 4.0)** paylaşılır. Orijinal metinlerden çevrilmiş, uyarlanmış ve Linux Mint ortamına göre yeniden düzenlenmiştir; değişiklik yapılmıştır. Orijinal sayfaların yazar geçmişi ilgili wiki sayfalarında görülebilir.

Gentoo, Gentoo Foundation'ın ticari markasıdır. Bu belge resmî bir Gentoo belgesi değildir ve Gentoo projesi tarafından onaylanmamıştır.

## Katkı

Hata, eksik veya güncelliğini yitirmiş bir komut bulursan [Issues](../../issues) üzerinden bildir. Bir komutu hangi donanımda (UEFI/BIOS, tek/çift disk) ve hangi Mint sürümünde denediğini yazarsan düzeltmesi kolaylaşır.

