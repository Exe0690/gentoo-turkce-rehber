# Portage temel kullanımı: paket arama, kurma ve kaldırma

> **Test durumu:** T1–T8 kullanıcının Gentoo sisteminde başarıyla çalıştırıldı. `app-misc/hello-2.12.3` kuruldu, arama ile doğrulandı, `--depclean` ile kaldırıldı ve son arama paketin kurulu olmadığını gösterdi.

Portage, Gentoo'nun paket yönetim sistemidir. Paketleri aramak, kurmak ve kaldırmak için çoğunlukla `emerge` komutu kullanılır. Bu sayfa temel bir örnek olarak `app-misc/hello` paketini izler. Yerel depo eşitleme tarihine ve sistem ayarlarına göre sürüm ve bağımlılık listesi farklı çıkabilir.

## Paket arama

T1 — Normal kullanıcıyla çalıştır:

~~~sh
emerge --search app-misc/hello
~~~

Paket adında arama yapar; paket kurmaz ve ayar değiştirmez. Çıktıda eşleşen paketi, kullanılabilir sürümü ve kurulu sürümü görebilirsin.

T2 — Normal kullanıcıyla çalıştır:

~~~sh
emerge --searchdesc 'Hello, world'
~~~

Paket açıklamalarında da arama yapar. Geniş bir kelime daha çok sonuç getirebilir.

## Kurulum planını görme

T3 — Normal kullanıcıyla çalıştır:

~~~sh
emerge --pretend --verbose app-misc/hello
~~~

`--pretend` yapılacak işlemi hesaplayıp gösterir, hiçbir paketi kurmaz. `--verbose` ek ayrıntıları, örneğin USE bayraklarını gösterir. Kullanıcının çıktısında bir paketlik plan göründü.

## Paket kurma

Kurulum sistemde değişiklik yapar ve root yetkisi ister. Önceki bölümdeki plan beklediğin gibiyse root kabuğunda şu komutu çalıştır:

~~~sh
emerge --ask app-misc/hello
~~~

`--ask`, kurulacak paketleri ve bağımlılıkları gösterip devam etmek isteyip istemediğini sorar. Listeyi dikkatle incele. Yalnızca `app-misc/hello` ve beklediğin değişiklikler görünüyorsa `y` yazarak onayla. Beklenmeyen paketler veya emin olmadığın bir durum varsa `n` yazıp dur; çıktıyı paylaş. Onay isteminde Enter varsayılan seçeneği kabul edebileceğinden, kararını açıkça `y` veya `n` yazarak ver.

Kurulumdan sonra paketin kurulu sürümünü kontrol et:

~~~sh
emerge --search app-misc/hello
~~~

## Paket kaldırma

Paket kaldırmak sistemde değişiklik yapar ve root yetkisi ister. Önce kaldırma planını yalnızca görüntüle:

~~~sh
emerge --pretend --verbose --depclean app-misc/hello
~~~

`--depclean`, kullanılmayan paketleri bağımlılıkları dikkate alarak temizler. Hedef paketin artık gerekli olmayan bağımlılıkları da listede çıkabilir. Bu nedenle listedeki her satırı incele. `app-misc/hello` dışında bir paket görünürse veya ne yapılacağından emin değilsen hiçbir şeyi onaylama; çıktıyı paylaş.

Planı anladıktan sonra, paketi gerçekten kaldırmak için:

~~~sh
emerge --ask --depclean app-misc/hello
~~~

Bu komut da işlem listesini gösterip onay ister. Listede beklemediğin bir şey varsa `n` yaz. Yalnızca kaldırılmasını beklediğin paketler görünüyorsa `y` ile devam et. Çıplak `emerge --unmerge` komutunu kullanma; bağımlılıkları aynı şekilde gözetmez.

Kaldırma sonrasında durumu kontrol et:

~~~sh
emerge --search app-misc/hello
~~~

Arama çıktısında kurulu sürüm artık görünmemelidir.

## Gentoo sisteminde test listesi

T1–T8 kullanıcının Gentoo sisteminde tamamlandı. Kurulumdan sonra arama çıktısı `2.12.3` sürümünü kurulu gösterdi. Kaldırma önizlemesi yalnızca `app-misc/hello-2.12.3` paketini listeledi; onaylı kaldırmadan sonraki arama çıktısı `Not Installed` gösterdi.

| No | Komut | Beklenen gözlem | Durum |
|---|---|---|---|
| T1 | `emerge --search app-misc/hello` | Paket bilgisi ve kurulu sürüm alanı | Tamamlandı |
| T2 | `emerge --searchdesc 'Hello, world'` | GNU Hello açıklamasına uyan arama sonucu | Tamamlandı |
| T3 | `emerge --pretend --verbose app-misc/hello` | Kurulum planı görünür; paket kurulmaz | Tamamlandı |
| T4 | Root kabuğunda `emerge --ask app-misc/hello` | Tek paketlik plan onaylandı; `app-misc/hello-2.12.3` kuruldu | Tamamlandı |
| T5 | `emerge --search app-misc/hello` | Kurulu sürüm `2.12.3` olarak göründü | Tamamlandı |
| T6 | Root kabuğunda `emerge --pretend --verbose --depclean app-misc/hello` | Yalnızca `app-misc/hello-2.12.3` kaldırma listesinde göründü; paket kaldırılmadı | Tamamlandı |
| T7 | Root kabuğunda `emerge --ask --depclean app-misc/hello` | Yalnızca `app-misc/hello-2.12.3` kaldırıldı | Tamamlandı |
| T8 | `emerge --search app-misc/hello` | `Latest version installed: [ Not Installed ]` göründü | Tamamlandı |

Kurulum ve kaldırma sonrasında Portage ayrıca PipeWire için korunmuş eski kütüphaneler bildirdi. Bu, `app-misc/hello` işlem listesinden ayrı sistem durumudur; Gentoo belgeleri bu kütüphaneleri kullanan paketlerin `@preserved-rebuild` ile yeniden derlenmesini önerir. Bu bakım işlemi bu test kapsamına dahil değildir.

## Gentoo Wiki karşılığı, kaynaklar ve lisans

Gentoo Wiki aramasında Handbook:AMD64/Working/Portage için Türkçe bir `/tr` sayfası bulamadım. İlgili Handbook:Parts/Working/Portage ve Handbook:X86/Working/Portage sayfalarının dil listelerinde de Türkçe görünmüyordu. Bu kontrol 2026-12-01 tarihinde yapıldı; Wiki'nin sayfa dil çubuğundan yeniden doğrulanabilir.

Bu sayfa özgün Türkçe anlatımla hazırlanmıştır ve aşağıdaki Gentoo belgelerine dayanır. Gentoo Wiki içeriğinden yapılan uyarlamalar kaynak belirtilerek CC BY-SA 4.0 lisansıyla paylaşılır:

- [Gentoo Handbook: AMD64 — Working with Portage](https://wiki.gentoo.org/wiki/Handbook:AMD64/Working/Portage)
- [Gentoo Wiki: Emerge](https://wiki.gentoo.org/wiki/Emerge)
- [Gentoo Wiki telif ve lisans bilgisi](https://wiki.gentoo.org/wiki/Gentoo_Wiki:Copyrights)
- [Gentoo emerge(1) man sayfası](https://dev.gentoo.org/~zmedico/portage/doc/man/emerge.1.html)
- [Gentoo Packages: app-misc/hello](https://packages.gentoo.org/packages/app-misc/hello)
