# MuinOS

MuinOS, x86-64 mimarisi icin hazirlanmis, egitim amacli ve grafik arayuzlu bir
isletim sistemi projesidir. Sistem sanal makine ortaminda calistirilmak uzere
duzenlenmis ve kullaniciya gorunen kisimlar MuinOS adi ile ozellestirilmistir.

## Temel Ozellikler

- sistem adi `MuinOS` olarak duzenlenmistir
- giris, boot ve masaustu metinleri sade hale getirilmistir
- varsayilan canli oturum bilgileri `local / muinos` olarak ayarlanmistir
- ozel duvar kagidi ve giris gorseli eklenmistir
- panel menusu ve masaustu kisayollari ders/proje kullanimina gore sadeleştirilmistir

## Hizli Kullanim

- kullanici adi: `local`
- parola: `muinos`
- masaustunde `Terminal`, `Dosyalar` ve proje notlari bulunur
- panel menusunde temel sistem araclari yer alir

## Derleme

Proje Linux, WSL veya Docker tabanli arac zinciri ile derlenebilir.
Olusan ISO dosyasi genellikle `image.iso` olarak uretilir.

## Proje Yapisi

- `boot/`: onyleyici
- `kernel/`: cekirdek
- `apps/`: kullanici uygulamalari
- `lib/`: kullanici alani kutuphaneleri
- `base/`: canli sistem dosya agaci
- `util/`: derleme ve paketleme araclari

## Rapor

Proje raporu repo icinde asagidaki dosyalarda yer almaktadir:

- `MuinOS_Proje_Raporu.pdf`
- `MuinOS_Proje_Raporu.html`
