# "Cloud Console" Üzerinden Kurulum
Aşağıdaki linke tıklayınız, karşınıza çıkan sekmeleri tıklayarak gerekli Cloud Console kurulum adımlarını tamamlayın:

[CLoud Console](https://console.cloud.google.com)

![](https://github.com/Tulinnnn/StreetBumps/blob/master/CloudConsole.png)

## Uygulamanıza "API KEY" Ekleyin
Bu bölüm, uygulamanız tarafından daha güvenli bir şekilde başvurulabilmesi için API KEY nasıl depolayacağınızı açıklar. API KEY sürüm kontrol sisteminizde kontrol etmemelisiniz, bu nedenle projenizin kök dizininde bulunan local.properties dosyasında saklamanızı öneririz. 

Bu görevi kolaylaştırmak için Android için Secrets Gradle Eklentisini kullanabilirsiniz.

## Eklentiyi yüklemek ve API anahtarınızı saklamak için:

1. Android Studio'da, kök düzeyinde build.gradle dosyanızı açın ve aşağıdaki kodu buildscript altındaki bağımlılıklar öğesine ekleyin.

`buildscript {`
    `dependencies {`
        `// ...`
        `classpath "com.google.android.libraries.mapsplatform.secrets-gradle-plugin:secrets-gradle-plugin:2.0.0"`
    `}`
`}`

2. Ardından, uygulama düzeyinde build.gradle dosyanızı açın ve eklentiler öğesine aşağıdaki kodu ekleyin.

`id com.google.android.libraries.mapsplatform.secrets-gradle-plugin`
        
3. Dosyayı kaydedin ve projenizi Gradle ile senkronize edin.
4. Proje düzeyindeki dizininizde local.properties dosyasını açın ve ardından aşağıdaki kodu ekleyin. YOUR_API_KEY'i API anahtarınızla değiştirin.

`MAPS_API_KEY=YOUR_API_KEY`

5. Dosyayı kaydedin ve projenizi Gradle ile senkronize edin.
6. AndroidManifest.xml dosyanızda com.google.android.geo.API_KEY adresine gidin ve Android:value niteliğini aşağıdaki gibi güncelleyin:
<meta-data
    android:name="com.google.android.geo.API_KEY"
    android:value="${MAPS_API_KEY}" />

    