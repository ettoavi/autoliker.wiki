[![FaceBook Like](https://ettoavi.github.io/autoliker/images/fb-like-small.jpg)][fb]

[fb]: https://script.google.com/macros/s/AKfycbwnQKFVEBESiEBASnbYTnKpn0fjgxNqXHb3Txk2V_s/dev


#__Facebook Autoliker & Autocomenter__

##Sebelum mulai
Anda harus memiliki akun google<br/>
copy semua file yang ada di folder AppScript ke AppScript di google anda

###Membuat Akses Token
###Medaftarkan Aplikasi

##Menjalankan Program
###Memilih / Mendaftarkan teman
###Me-non-Aktifkan teman

<br/><br/>
___
##Membuat Schedule
```java
 scheduler.config = function(bypass) {
    scheduler.MaxLike = 4;
    sundulText.all.status_id ("662423326_10155125291353327"); // --> to my status
    sundulText.add('sen',"662423326_10154904488863327");
    sundulText.add('sel',"662423326_10154906590953327");

    ... 

    scheduler.add('17:55','18:20','Shalat Maghrib'           ,true  ,ofile.deactivatePostDelayedEngine);
    scheduler.add('18:20','19:00','Menjelang Isya'           ,true  ,ofile.activatePostDelayedEngine);
    scheduler.add('19:00','19:35','Sholat Isya'              ,true  ,ofile.deactivatePostDelayedEngine);
    scheduler.add('19:35','23:59','Kegiatan Malam'           ,true  ,ofile.activatePostDelayedEngine);
 }
```

##Menggunakan Google Foto