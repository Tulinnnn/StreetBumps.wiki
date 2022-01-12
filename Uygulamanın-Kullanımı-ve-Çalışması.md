Uygulamanın kullanılabilmesi için gereklilikler:
* Accelerometer(ivmeölçer) Sensörlü Akıllı Telefon
* GPS ile Konum Erişii
* Kullanıcı Hesabı Oluşturulması


# Kullanıcı Girişi

Uygulama kullanıcı hesabı mevcut değilse; 

* Hesap oluşturulacak E-mail ve Şifre bilgileri kullanılarak "Sing Up" butonu ile hızlıca hesap oluşturulabilmektedir.

Kullanıcı hesabı mevcut ise bilgiler girilerek "Log In" butonu ile giriş yapılabilir.

![](https://github.com/Tulinnnn/StreetBumps/blob/master/user-login.png)


# Uygulama Ana Ekranı

Kullanıcı girişi yapıldıktan sonra ana ekrana ulaşılmaktadır. Uygulama ana ekranı iki bölümden oluşmaktadır:
* Harita bölümü: Kullanıcının konum bilgisi alınarak harita üzerinden gösterilmektedir.


* Bildirim Butonları: Bu alanda kullanıcı sokakta karşılaştığı; tümsek, çukur, yol çatlakları çöp birikintisi, hayvan ölüsü, doberman gibi olumsuz durumlarını harita üzerinde bildirebileceği butonlar yer almaktadır. 
Butonlara basıldığında harita üzerine buton ikonları yerleşecek ve bilgiler veritabanına kaydedilecektir.
 ![](https://github.com/Tulinnnn/StreetBumps/blob/master/get_location.png)  ![](https://github.com/Tulinnnn/StreetBumps/blob/master/buttos.png) 

# Otomatik Çukur Tümsek Algılama

Sensörlerden alınan bilgilerde değişiklik algılandığında sağda, solda; çukur, tümsek tespit edilmektedir. Tespit edilen bilgi kullanıcıya pop-up window mesajı olarak bildirilmektedir ve kullanıcıya 3 seçenek sunulmaktadı:
*** Yes:** Kullanıcı bilgiyi onaylar ve bilgi haritada işaretlenir; veritabanına kaydedilir.
*** No:** Kullanıcı bilginin yanlış olduğunu bildirir ve herhangi bir işlem yapılmaz.
*** Remind Me Later:** Daha sonra tekrar sorulur.

**Not:** Kullanıcı cevap butonlardan birine basmazsa mesaj 5sn sonra ekrandan kaldırılır.

![](https://github.com/Tulinnnn/StreetBumps/blob/master/sensor-pop-up.png) 


