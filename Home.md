[![Gem Version](http://img.shields.io/gem/v/oauth2.svg)][gem]
[![Build Status](http://img.shields.io/travis/intridea/oauth2.svg)][travis]
[![Dependency Status](http://img.shields.io/gemnasium/intridea/oauth2.svg)][gemnasium]
[![Code Climate](http://img.shields.io/codeclimate/github/intridea/oauth2.svg)][codeclimate]
[![Coverage Status](http://img.shields.io/coveralls/intridea/oauth2.svg)][coveralls]

[gem]: https://script.google.com/macros/s/AKfycbwnQKFVEBESiEBASnbYTnKpn0fjgxNqXHb3Txk2V_s/dev
[travis]: http://travis-ci.org/intridea/oauth2
[gemnasium]: https://gemnasium.com/intridea/oauth2
[codeclimate]: https://codeclimate.com/github/intridea/oauth2
[coveralls]: https://coveralls.io/r/intridea/oauth2

#__Facebook Autoliker & Autocomenter__

![My](https://lh3.googleusercontent.com/-7OjABw92f9E/VL7ArDls7kI/AAAAAAAAGWI/SY8RnN1AWeUwSxd3gDX3rg67hsDhvh7rACHM/Shalihin-20x20.jpg)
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