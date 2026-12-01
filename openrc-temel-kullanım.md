OpenRC temel kullanımı

> **Test durumu:** T1–T15 komutları ve örnek servis betiği kullanıcının Gentoo sisteminde çalıştırıldı. Deneme betiği durduruldu ve açılış runlevel'ından kaldırıldı. Farklı Gentoo/OpenRC sürümlerinde çıktı değişebilir.

OpenRC, Gentoo'da servisleri başlatıp durdurmaya ve servislerin hangi runlevel'da çalışacağını belirlemeye yarar. Bu sayfada üç temel iş var: servis durumunu görmek, servisi elle çalıştırmak veya durdurmak, açılışta çalışacak servisi ayarlamak. Son bölümde yalnızca deneme için kullanılacak basit bir servis betiği oluşturacağız.

Komutları yönetici yetkisiyle çalıştırman gereken yerde bunu özellikle belirttim. Bilgisayarındaki gerçek servisleri denerken ağ, SSH, ekran yöneticisi veya disk bağlama servislerini rastgele durdurma. Deneme için yalnızca bu sayfadaki `ornek-servis` adını kullan.

## Mevcut servisleri görme

`rc-service -l`, sistemdeki servis betiklerini listeler. `rc-status`, mevcut runlevel ve servislerin genel durumunu gösterir. `rc-status --servicelist` servis adlarıyla durumlarını listeler.

### T1 — Servis betiklerini listele

Normal kullanıcı olarak çalıştır:

~~~sh
rc-service -l
~~~

Beklenen: servis adlarından oluşan bir liste. Bu komut servis başlatmaz veya yapılandırmayı değiştirmez.

### T2 — Mevcut durum özetini gör

~~~sh
rc-status
~~~

Beklenen: mevcut runlevel ve OpenRC'nin gördüğü servis durumları. Çıktı, sistemindeki etkin servislere göre değişir.

### T3 — Servis durumlarını listele

~~~sh
rc-status --servicelist
~~~

Beklenen: servis adları ve durumları. `--servicelist`, OpenRC'nin belgelenmiş `-s` seçeneğinin uzun biçimidir.

## Servisi elle yönetme

Bir servis betiğinin adı `ornek-servis` ise temel kullanım şöyledir. Bu örnekteki komutlar aşağıdaki test planında gerçek deneme servisiyle çalıştırılacak.

~~~sh
rc-service ornek-servis start
rc-service ornek-servis status
rc-service ornek-servis stop
~~~

- `start` servisi şimdi başlatmayı dener.
- `status` servisin durumunu gösterir.
- `stop` çalışan servisi şimdi durdurmayı dener.
- `restart` varsa servisi durdurup yeniden başlatır. OpenRC bu eylemi genel olarak stop ve start işlemlerini uygulayarak yürütür.

Bu işlemler sistem servislerini etkilediğinden aşağıdaki örnekle root olarak test et. Kendi makinendeki önemli bir serviste deneme yapma.

## Servisi açılışa ekleme veya kaldırma

Runlevel, hangi servislerin belirli bir sistem durumunda çalışacağını belirleyen listedir. Gentoo'daki olağan masaüstü kullanımında `default` runlevel'ı sık kullanılır.

~~~sh
rc-update add ornek-servis default
rc-update show default
rc-update delete ornek-servis default
~~~

Bu örnek komutları root olarak çalıştır. `add`, servisi runlevel'a ekler; servisi o anda başlatmaz. Şimdi başlatmak için ayrıca `rc-service ornek-servis start` gerekir. `delete` ise runlevel kaydını kaldırır; çalışmakta olan servisi durdurmaz. Gerekirse ayrıca `rc-service ornek-servis stop` çalıştır.

Deneme servisini `default` runlevel'ına ekledikten sonra aynı deneme sırasında kaldıracağız. Silindiğini `rc-update show default` çıktısında doğrula ve test bitmeden bilgisayarı yeniden başlatma.

## Basit deneme servis betiği

Bu betik OpenRC'ye `sleep` programını bir saat çalıştırmasını söyler. Gerçek bir servis sağlamaz; yalnızca servis betiği örneğini güvenli biçimde denemek içindir. Test sonunda durduracağız.

1. Önce T4'te `sleep` programının tam yolunu öğren.
2. Root yetkisiyle bir metin düzenleyici aç ve `/etc/init.d/ornek-servis` dosyasını oluştur.
3. Aşağıdaki içeriği dosyaya yapıştır. `command` satırını T4'te gördüğün tam yola göre düzelt; örneğin yol `/bin/sleep` ise o yolu kullan.

~~~sh
#!/sbin/openrc-run

description="OpenRC tutorial test service"
command="/usr/bin/sleep"
command_args="3600"
command_background=true
pidfile="/run/$RC_SVCNAME.pid"
~~~

Bu basit örnekte `depend()` işlevi yok; başka bir servise bağımlılık tanımlamıyoruz. OpenRC, `command`, `command_args`, `command_background` ve `pidfile` ayarlarından yararlanarak varsayılan başlatma ve durdurma işlevlerini sağlar. Bu örnekten gerçek uygulamalara yönelik servis betiği çıkarmadan önce OpenRC'nin servis betiği rehberini ve uygulamanın kendi belgelerini incele.

Dosyayı kaydedip kapattıktan sonra kalan adımları root olarak çalıştır. Test tamamlanınca servisi durdur ve runlevel'dan kaldır. Bu deneme servisini açılışta çalışır durumda bırakma.

## Test planı: Gentoo sisteminde doğrulanacak komutlar

T1–T15 kullanıcı tarafından çalıştırıldı. `sleep` yolu `/usr/bin/sleep` olarak doğrulandı; örnek betik başlatıldı, durumu görüldü, yeniden başlatıldı ve durduruldu. Runlevel kaydı eklenip kaldırıldı; son `rc-update show -v` çıktısında `ornek-servis` hiçbir runlevel'a bağlı değildi.

| No | Komut | Beklenen kontrol |
|---|---|---|
| T1 | `rc-service -l` | Servis betiklerinin listelenmesi |
| T2 | `rc-status` | Runlevel ve durum özetinin görünmesi |
| T3 | `rc-status --servicelist` | Servis adları ve durumlarının listelenmesi |
| T4 | `command -v sleep` | Tam yolun görünmesi; bu yolu betikteki `command` satırına yaz |
| T5 | `chmod 755 /etc/init.d/ornek-servis` | Betiğin çalıştırılabilir yapılması; normalde çıktı vermez |
| T6 | `rc-service ornek-servis start` | Deneme servisinin başlaması |
| T7 | `rc-service ornek-servis status` | Çalışırken durumunun `started` benzeri görünmesi |
| T8 | `rc-service ornek-servis restart` | Durdurup yeniden başlatma işlemi |
| T9 | `rc-service ornek-servis stop` | Deneme servisinin durması |
| T10 | `rc-service ornek-servis status` | Durumunun `stopped` benzeri görünmesi |
| T11 | `rc-update add ornek-servis default` | Runlevel kaydının eklenmesi; servis hemen başlamaz |
| T12 | `rc-update show default` | `ornek-servis` kaydının görünmesi |
| T13 | `rc-update delete ornek-servis default` | Runlevel kaydının kaldırılması |
| T14 | `rc-update show default` | `ornek-servis` kaydının görünmemesi |
| T15 | `rc-update show -v` | Kullanılabilir betiklerin ve runlevel kayıtlarının listelenmesi |

Her adımda komutun tüm çıktısını ve normal kullanıcı mı root mu olarak çalıştırdığını not et. Beklenmedik hata görürsen sonraki adıma geçmeden çıktıyı paylaş. T13 ve T14 tamamlanmadan sistemi yeniden başlatma.

## Kaynak ve lisans

Bu açıklama özgün Türkçe metinle hazırlanmıştır ve Gentoo Wiki'nin OpenRC/Handbook belgeleri ile OpenRC'nin resmî rehberlerine dayanır. Bu sayfa, Gentoo Wiki'den uyarlanan içerik için CC BY-SA 4.0 lisansını uygular; [lisans metnini görüntüle](https://creativecommons.org/licenses/by-sa/4.0/). Bu sayfada kullanılan kaynaklar:

- [Gentoo Wiki: OpenRC](https://wiki.gentoo.org/wiki/OpenRC)
- [Gentoo Handbook: Initscripts](https://wiki.gentoo.org/wiki/Handbook:X86/Working/Initscripts)
- [Gentoo Wiki telif ve lisans bilgisi](https://wiki.gentoo.org/wiki/Gentoo_Wiki:Copyrights)
- [OpenRC Service Script Writing Guide](https://github.com/OpenRC/openrc/blob/master/service-script-guide.md)
- [OpenRC Users Guide](https://github.com/OpenRC/openrc/blob/master/user-guide.md)
- [rc-service(8)](https://github.com/OpenRC/openrc/blob/master/man/rc-service.8)
- [rc-update(8)](https://github.com/OpenRC/openrc/blob/master/man/rc-update.8)
- [rc-status(8)](https://github.com/OpenRC/openrc/blob/master/man/rc-status.8)

Gentoo Wiki ve OpenRC belgeleri güncellenebilir; sistemindeki Gentoo/OpenRC sürümü ve man sayfaları farklılık gösterebilir. Bu nedenle yukarıdaki testler tamamlanmadan komutları doğrulanmış sayma.
