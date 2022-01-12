## Önkoşullar
1. Android Studio'yu en son sürümüne yükleyin veya güncelleyin.

2. Projenizin şu gereksinimleri karşıladığından emin olun:
 * API sürümü 19 (KitKat) veya üzerini hedefler
 * Android 4.4 veya üstünü kullanır
 * Şu sürüm gereksinimlerini karşılamayı içeren Jetpack'i (AndroidX) kullanır:
 * com.android.tools.build:gradle v3.2.1 veya üstü
 * compileSdkVersion 28 veya üstü

3. Uygulamanızı çalıştırmak için fiziksel bir cihaz kurun veya bir emulatör kullanın.
Google Play hizmetlerine bağımlı olan Firebase SDK'larının, cihazın veya öykünücünün Google Play hizmetlerinin yüklü olmasını gerektirdiğini unutmayın.

4. Google hesabınızı kullanarak Firebase'de oturum açın.

Halihazırda bir Android projeniz yoksa ve yalnızca bir Firebase ürününü denemek istiyorsanız, hızlı başlangıç örneklerimizden birini indirebilirsiniz.

## "Firebase Console" Kullanarak Firebase'i Ekleme
Firebase'i uygulamanıza eklemek, hem Firebase konsolundaki hem de açık Android projenizdeki görevleri içerir (örneğin, Firebase yapılandırma dosyalarını konsoldan indirirsiniz, ardından bunları Android projenize taşırsınız).

**Adım 1 :** Bir Firebase Projesi Oluşturma
Firebase'i Android uygulamanıza eklemeden önce Android uygulamanıza bağlanmak için bir Firebase projesi oluşturmanız gerekir.
1. Firebase Konsolunda Proje Ekle'ye tıklayın.
* Firebase kaynaklarını mevcut bir Google Cloud projesine eklemek için proje adını girin veya açılır menüden seçin.

* Yeni bir proje oluşturmak için istediğiniz proje adını girin. Proje adının altında görüntülenen proje kimliğini de isteğe bağlı olarak düzenleyebilirsiniz
2. İstenirse, Firebase şartlarını inceleyin ve kabul edin .

3. Devam'ı tıklayın .

4. (İsteğe bağlı) Aşağıdaki Firebase ürünlerinden herhangi birini kullanarak en iyi deneyimi yaşamanızı sağlayan projeniz için Google Analytics'i kurun:
* Firebase Crashlytics
* Firebase Tahminleri
* Firebase Bulut Mesajlaşma
* Firebase Uygulama İçi Mesajlaşma
* Firebase Uzaktan Yapılandırma
* Firebase A/B Testi
Ya mevcut bir Google Analytics hesabını seçin ya da yeni bir hesap oluşturun.

Yeni bir hesap oluşturursanız, Analytics raporlama konumunuzu seçin ve ardından projeniz için veri paylaşımı ayarlarını ve Google Analytics şartlarını kabul edin.
Tıklayın proje oluşturun (veya Firebase ekle Varolan Google Bulut projesini kullanıyorsanız,).

5. Firebase, Firebase projeniz için kaynakları otomatik olarak sağlar. İşlem tamamlandığında, Firebase konsolundaki Firebase projenizin genel bakış sayfasına yönlendirileceksiniz.

**Adım 2:** Uygulamanızı Firebase'e Kaydetme

Firebase'i Android uygulamanızda kullanmak için uygulamanızı Firebase projenize kaydetmeniz gerekir. Uygulamanızı kaydetmeye genellikle uygulamanızı projenize "eklemek" denir.
1. Git Firebase konsoluna .

2. Projeye genel bakış sayfasının ortasındaki Android simgesine (plat_android) veya kurulum iş akışını başlatmak için Uygulama ekle'yi seçin .

3. Android paket adı alanına uygulamanızın paket adını girin .
4. (İsteğe bağlı) Diğer uygulama bilgilerini girin: Uygulama takma adı ve Hata ayıklama imzalama sertifikası SHA-1 .
5. Uygulamayı kaydeti tıklayın.



**Adım 3 :** Bir Firebase Yapılandırma Dosyası Ekleme

1. Firebase Android yapılandırma dosyasını uygulamanıza ekleyin:

 * Firebase Android yapılandırma dosyanızı ( ) edinmek için google-services.json'u İndir'i tıklayın google-services.json.

 * Yapılandırma dosyanızı uygulamanızın modül (uygulama düzeyi) dizinine taşıyın.


2. Uygulamanızda Firebase ürünlerini etkinleştirmek için google-services eklentisini Gradle dosyalarınıza ekleyin.

a. Kök düzeyinde (proje düzeyinde) Gradle dosyanıza ( build.gradle), Google Services Gradle eklentisini dahil etmek için kurallar ekleyin. Google'ın Maven deposuna da sahip olduğunuzu kontrol edin.

``` 
buildscript {

  repositories {
    // Check that you have the following line (if not, add it):
    google()  // Google's Maven repository
  }

  dependencies {
    // ...

    // Add the following line:
    classpath 'com.google.gms:google-services:4.3.10'  // Google Services plugin
  }
}

allprojects {
  // ...

  repositories {
    // Check that you have the following line (if not, add it):
    google()  // Google's Maven repository
    // 
  }
}
```

b. Modülünüzde (uygulama düzeyinde) Gradle dosyanızda (genellikle app/build.gradle), Google Services Gradle eklentisini uygulayın:

```
apply plugin: 'com.android.application'
// Add the following line:
apply plugin: 'com.google.gms.google-services'  // Google Services plugin

android {
  // 
}
```
**Adum 4 :** Uygulamaya Firebase SDK'ları Ekleme
1. Firebase Android BoM'yi kullanarak, uygulamanızda kullanmak istediğiniz Firebase ürünlerinin bağımlılıklarını bildirin . Bunları modülünüzde (uygulama düzeyinde) Gradle dosyanızda (genellikle app/build.gradle) bildirin .
```
dependencies {
  // ...

  // Import the Firebase BoM
  implementation platform('com.google.firebase:firebase-bom:29.0.3')

  // When using the BoM, you don't specify versions in Firebase library dependencies

  // Declare the dependency for the Firebase SDK for Google Analytics
  implementation 'com.google.firebase:firebase-analytics-ktx'

  // Declare the dependencies for any other desired Firebase products
  // For example, declare the dependencies for Firebase Authentication and Cloud Firestore
  implementation 'com.google.firebase:firebase-auth-ktx'
  implementation 'com.google.firebase:firebase-firestore-ktx'
}
```
2. Tüm bağımlılıkların gerekli sürümlere sahip olduğundan emin olmak için uygulamanızı senkronize edin.