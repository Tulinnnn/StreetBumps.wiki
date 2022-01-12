# Android Hızlı Başlangıç için Haritalar SDK'sı
Android Studio için Google Haritalar şablonunu kullanarak bir harita görüntüleyen bir Android uygulaması oluşturun. Kurmak istediğiniz mevcut bir Android Studio projeniz varsa, bkz. Proje Yapılandırması.Bu hızlı başlangıç, Java veya Kotlin ile temel Android geliştirmeye aşina olan geliştiriciler için tasarlanmıştır.
## Geliştirme ortamını ayarlayın
1. Android Studio gerekli. Henüz yapmadıysanız, indirin ve yükleyin.
2. Google Play hizmetleri SDK'sını Android Studio'ya ekleyin. Android için Haritalar SDK'sı, SDK Yöneticisi aracılığıyla ekleyebileceğiniz Google Play hizmetleri SDK'sının bir parçası olarak dağıtılır.
## Google Haritalar Projesi Oluşturma
1. Android Studio'yu açın ve Android Studio'ya Hoş Geldiniz penceresinde Yeni Proje Oluştur'a tıklayın.
2. Yeni Proje penceresinde, Telefon ve Tablet kategorisi altında "Google Mapr Activity" seçin ve ardından İleri'ye tıklayın.
3. Google Map Activity formunu tammalayın:
* Dili Java veya Kotlin olarak ayarlayın. Her iki dil de Android için Haritalar SDK'sı tarafından tam olarak desteklenir. 
* Minimum SDK'yı test cihazınız tarafından desteklenen bir Android SDK sürümüne ayarlayın.
4. Bitir'i tıklayın.
Projenizi oluşturmayı bitirdiğinizde, Android Studio Gradle'ı başlatacak ve projeyi oluşturacaktır. Bu biraz zaman alabilir. Derleme tamamlandığında, Android Studio google_maps_api.xml ve MapsActivity dosyalarını açacaktır. Etkinliğinizin adı farklı olabilir, ancak bu, kurulum sırasında yapılandırdığınız ad olacaktır.
google_maps_api.xml dosyası, bir Google Haritalar API anahtarının alınmasına ve ardından dosyaya eklenmesine ilişkin talimatları içerir. API anahtarınızı dosyaya eklemeyin. Bunu yapmak, API anahtarınızı daha az güvenli bir şekilde saklar. Bunun yerine, bir sonraki bölümdeki talimatları izleyin.

