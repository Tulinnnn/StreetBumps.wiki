## Sensörlere Genel Bakış 
Android destekli cihazların çoğunda hareket, yön ve çeşitli çevresel koşulları ölçen yerleşik sensörler bulunur. Bu sensörler, yüksek hassasiyet ve doğrulukla ham veri sağlama yeteneğine sahiptir ve üç boyutlu cihaz hareketini veya konumlandırmasını izlemek veya bir cihazın yakınındaki ortam ortamındaki değişiklikleri izlemek istiyorsanız kullanışlıdır. Örneğin, bir oyun, eğme, sallama, döndürme veya sallanma gibi karmaşık kullanıcı hareketlerini ve hareketlerini anlamak için bir cihazın yerçekimi sensöründen gelen okumaları izleyebilir. Benzer şekilde, bir hava durumu uygulaması, çiğlenme noktasını hesaplamak ve raporlamak için bir cihazın sıcaklık sensörünü ve nem sensörünü kullanabilir veya bir seyahat uygulaması, bir pusula yönünü bildirmek için jeomanyetik alan sensörünü ve ivmeölçeri kullanabilir.

### Hareket sensörleri
Bu sensörler, üç eksen boyunca hızlanma kuvvetlerini ve dönme kuvvetlerini ölçer. Bu kategori ivmeölçerleri, yerçekimi sensörlerini, jiroskopları ve dönme vektör sensörlerini içerir.

### Çevre sensörleri
Bu sensörler, ortam hava sıcaklığı ve basıncı, aydınlatma ve nem gibi çeşitli çevresel parametreleri ölçer. Bu kategori barometreleri, fotometreleri ve termometreleri içerir.

### Konum sensörleri
Bu sensörler, bir cihazın fiziksel konumunu ölçer. Bu kategori oryantasyon sensörlerini ve manyetometreleri içerir.

Android sensör çerçevesini kullanarak cihazda bulunan sensörlere erişebilir ve ham sensör verilerini elde edebilirsiniz. Sensör çerçevesi, sensörle ilgili çok çeşitli görevleri gerçekleştirmenize yardımcı olan çeşitli sınıflar ve arabirimler sağlar. Örneğin, aşağıdakileri yapmak için sensör çerçevesini kullanabilirsiniz:

Bir cihazda hangi sensörlerin mevcut olduğunu belirleyin.
Maksimum menzili, üreticisi, güç gereksinimleri ve çözünürlüğü gibi bireysel bir sensörün yeteneklerini belirleyin.
Ham sensör verilerini alın ve sensör verilerini aldığınız minimum hızı tanımlayın.
Sensör değişikliklerini izleyen sensör olay dinleyicilerini kaydedin ve kaydını kaldırın.
Bu konu, Android platformunda bulunan sensörlere genel bir bakış sağlar. Ayrıca sensör çerçevesine bir giriş sağlar.



|sensör|	Tip	|Açıklama	|Ortak Kullanım Alanları|
|------|----------------|---------------|-----------------------|
|TYPE_ACCELEROMETER|	Donanım |	Yerçekimi kuvveti de dahil olmak üzere üç fiziksel eksenin tamamında (x, y ve z) bir cihaza uygulanan ivme kuvvetini m/s 2 cinsinden ölçer . |	Hareket algılama (sallama, eğme, vb.).|
|TYPE_AMBIENT_TEMPERATURE   | 	Donanım |	Ortam oda sıcaklığını Santigrat derece (°C) cinsinden ölçer. Aşağıdaki nota bakın.	| Hava sıcaklıklarının izlenmesi. |
|TYPE_GRAVITY|	Yazılım veya Donanım|	Bir cihaza üç fiziksel eksenin tamamında (x, y, z) uygulanan yerçekimi kuvvetini m/s 2 cinsinden ölçer .|	Hareket algılama (sallama, eğme, vb.).|
|TYPE_GYROSCOPE|	Donanım|	Bir aygıtın üç fiziksel eksenin (x, y ve z) her biri etrafında rad/s cinsinden dönüş hızını ölçer.|	Dönme algılama (dönüş, dönüş vb.).|
|TYPE_LIGHT|	Donanım	|Ortam ışık seviyesini (aydınlatma) lx cinsinden ölçer.|	Ekran parlaklığını kontrol etme.|
|TYPE_LINEAR_ACCELERATION|	Yazılım veya Donanım|	Yerçekimi kuvveti hariç, bir cihaza üç fiziksel eksenin tamamında (x, y ve z) uygulanan ivme kuvvetini m/s 2 cinsinden ölçer .|	Tek bir eksen boyunca ivmeyi izleme.|
|TYPE_MAGNETIC_FIELD|	Donanım|	Her üç fiziksel eksen (x, y, z) için ortamdaki jeomanyetik alanı μT cinsinden ölçer.|	Pusula oluşturmak.|
|TYPE_ORIENTATION|	Yazılım|Bir aygıtın üç fiziksel eksenin (x, y, z) tümü etrafında yaptığı dönüş derecelerini ölçer.| API seviyesi 3'ten itibaren, getRotationMatrix() yöntem ile birlikte yerçekimi sensörünü ve jeomanyetik alan sensörünü kullanarak bir cihaz için eğim matrisi ve dönüş matrisi elde edebilirsiniz .	Cihaz konumunun belirlenmesi.|
|TYPE_PRESSURE|	Donanım	|Ortam hava basıncını hPa veya mbar cinsinden ölçer.|	Hava basıncı değişikliklerinin izlenmesi.|
|TYPE_PROXIMITY|	Donanım	|Bir cihazın görüntüleme ekranına göre bir nesnenin yakınlığını cm cinsinden ölçer. Bu sensör tipik olarak bir ahizenin bir kişinin kulağına tutulup tutulmadığını belirlemek için kullanılır.	|Arama sırasında telefonun konumu.|
|TYPE_RELATIVE_HUMIDITY|	Donanım|	Bağıl ortam nemini yüzde (%) olarak ölçer.|	Çiğ noktası, mutlak ve bağıl nemin izlenmesi.|
|TYPE_ROTATION_VECTOR|	Yazılım veya Donanım|	Cihazın dönüş vektörünün üç öğesini sağlayarak bir cihazın yönünü ölçer.|	Hareket algılama ve dönüş algılama.|
|TYPE_TEMPERATURE|	Donanım	|Cihazın sıcaklığını Santigrat derece (°C) cinsinden ölçer.| Bu sensör uygulaması, cihazlar arasında değişiklik gösterir ve bu sensör, API Seviye 14'teki sensörle değiştirildiTYPE_AMBIENT_TEMPERATURE	Sıcaklıkların izlenmesi.|