# Ham Verilerle Çalışmak

Aşağıdaki sensörler, uygulamanıza, cihaza uygulanan doğrusal ve dönme kuvvetleri hakkında ham veriler sağlar. Bu sensörlerden gelen değerleri etkin bir şekilde kullanmak için yerçekimi gibi faktörleri ortamdan filtrelemeniz gerekir. Gürültüyü azaltmak için değerlerin eğilimine bir yumuşatma algoritması da uygulamanız gerekebilir.

# ivmeölçerin Kullanılması

Bir hızlanma sensörü, yerçekimi kuvveti de dahil olmak üzere cihaza uygulanan ivmeyi ölçer. Aşağıdaki kod, varsayılan hızlanma sensörünün bir örneğini nasıl alacağınızı gösterir:

```
val sensorManager = getSystemService(Context.SENSOR_SERVICE) as SensorManager
val sensor: Sensor? = sensorManager.getDefaultSensor(Sensor.TYPE_ACCELEROMETER)
```

Kavramsal olarak, bir ivme sensörü , aşağıdaki ilişkiyi kullanarak sensörün kendisine (<img src="https://latex.codecogs.com/svg.image?&space;F_{s}\" title=" F_{s}\" /> ) uygulanan kuvvetleri ölçerek bir cihaza (<img src="https://latex.codecogs.com/svg.image?&space;A_{D}\" title=" A_{D}\" /> ) uygulanan ivmeyi belirler :

<img src="https://latex.codecogs.com/svg.image?A_{D}=-\frac{1}{mass}\sum&space;F_{s}\" title="A_{D}=-\frac{1}{mass}\sum F_{s}\" />

Bununla birlikte, yerçekimi kuvveti her zaman aşağıdaki ilişkiye göre ölçülen ivmeyi etkiler:

<img src="https://latex.codecogs.com/svg.image?A_{D}=-g-\frac{1}{mass}\sum&space;F_{s}\" title="A_{D}=-g-\frac{1}{mass}\sum F_{s}\" />

Cihaz bir masa üzerine otururken (ve hızlanma yok); akselerometre / g = 9.81m/<img src="https://latex.codecogs.com/svg.image?s^{2}" title="s^{2}" /> lik bir büyüklük okur . Cihaz serbest düşme sırasında ve bu nedenle 9.81 m/<img src="https://latex.codecogs.com/svg.image?s^{2}" title="s^{2}" /> 'lik hızla yere doğru hızlanırken Benzer şekilde, kendi ivmesi g = 0 m / <img src="https://latex.codecogs.com/svg.image?s^{2}" title="s^{2}" /> arasında bir büyüklük okur . Bu nedenle, cihazın gerçek ivmesini ölçmek için yerçekimi kuvvetinin katkısı ivmeölçer verilerinden çıkarılmalıdır. Bu, yüksek geçiren bir filtre uygulanarak elde edilebilir. Tersine, yerçekimi kuvvetini izole etmek için bir alçak geçiren filtre kullanılabilir. Aşağıdaki örnek, bunu nasıl yapabileceğinizi gösterir:
```
override fun onSensorChanged(event: SensorEvent) {
    // In this example, alpha is calculated as t / (t + dT),
    // where t is the low-pass filter's time-constant and
    // dT is the event delivery rate.

    val alpha: Float = 0.8f

    // Isolate the force of gravity with the low-pass filter.
    gravity[0] = alpha * gravity[0] + (1 - alpha) * event.values[0]
    gravity[1] = alpha * gravity[1] + (1 - alpha) * event.values[1]
    gravity[2] = alpha * gravity[2] + (1 - alpha) * event.values[2]

    // Remove the gravity contribution with the high-pass filter.
    linear_acceleration[0] = event.values[0] - gravity[0]
    linear_acceleration[1] = event.values[1] - gravity[1]
    linear_acceleration[2] = event.values[2] - gravity[2]
}
```
İvmeölçerler standart sensör koordinat sistemini kullanır . Pratikte bu, bir cihaz doğal yöneliminde bir masanın üzerine düz olarak yerleştirildiğinde aşağıdaki koşulların geçerli olduğu anlamına gelir:

* Cihazı sol tarafa iterseniz (böylece sağa hareket eder) x ivme değeri pozitiftir.

* Cihazı A m/<img src="https://latex.codecogs.com/svg.image?s^{2}" title="s^{2}" /> ivme ile gökyüzüne doğru iterseniz, z ivme değeri A + 9.81'e eşittir, bu da cihazın ivmesi (+A m/<img src="https://latex.codecogs.com/svg.image?s^{2}" title="s^{2}" /> ) eksi yerçekimi kuvvetine karşılık gelir. (-9.81 m/<img src="https://latex.codecogs.com/svg.image?s^{2}" title="s^{2}" /> ).
* Sabit cihaz, cihazın ivmesine karşılık gelen +9.81 ivme değerine sahip olacaktır (0 m/<img src="https://latex.codecogs.com/svg.image?s^{2}" title="s^{2}" /> eksi yerçekimi kuvveti, -9.81 m/<img src="https://latex.codecogs.com/svg.image?s^{2}" title="s^{2}" /> ).


# Accelerometer Sensörünün Proje İmplementesyonu

![](https://github.com/Tulinnnn/StreetBumps/blob/master/xyz.png)
> Uygulamada ivmeölçer sensör verisi okunarak değişiklik algılandığında; 
> *  X ekseninde algılanan pozitif yönlü ani  değişiklikler "Sol tarafta çukur",
> *  X ekseninde algılanan negatif yönlü değişiklikler "Sağ  tarafta çukur", 
> *  Y ekseninde algılanan pozitif yönlü ani  değişiklikler "Sol tarafta tümsek",*  Y ekseninde algılanan negatif yönlü değişiklikler "Sağ tarafta tümsek",  olarak sınıflandırılmıştır.


```
override fun onSensorChanged(event: SensorEvent) {
        val alpha: Float = 0.8f

        // Isolate the force of gravity with the low-pass filter.
        gravity[0] = alpha * gravity[0] + (1 - alpha) * event.values[0]
        gravity[1] = alpha * gravity[1] + (1 - alpha) * event.values[1]
        gravity[2] = alpha * gravity[2] + (1 - alpha) * event.values[2]

        // Remove the gravity contribution with the high-pass filter.
        linear_acceleration[0] = event.values[0] - gravity[0]
        linear_acceleration[1] = event.values[1] - gravity[1]
        linear_acceleration[2] = event.values[2] - gravity[2]
        //Hold old data

        old_axisX = axisX
        old_axisY=axisY
        old_axisZ=axisZ

        //Get filtered sensor inf
        axisX =  linear_acceleration[0]
        axisY =   linear_acceleration[1]
        axisZ =  linear_acceleration[2]

        //Checking for rotation
        if(old_axisX-axisX>3) {


            autoDialog("Attention!",
                "Is there any street anomaly in current location? We detect a hole on left side. Is it a correct detecting? ",
                "we put this info on the map, thank you.",
                "Sorry for that.",
                "This location is recorded, we will as againThis location is recorded, we will as again",
                "A Big Hole",
                "hole")

        }

         else if(old_axisX-axisX<-3){


           autoDialog("Attention!",
           "Is there any street anomaly in current location? We detect a hole on right side. Is it a correct detecting? ",
           "we put this info on the map, thank you.",
           "Sorry for that.",
           "This location is recorded, we will as againThis location is recorded, we will as again",
           "A Big Hole",
           "hole")



          }
        else if(old_axisY-axisY>3){

            autoDialog("Attention!",
                "Is there any street anomaly in current location?  We detect a big hole. Is it a correct detecting? ",
                "we put this info on the map, thank you.",
                "Sorry for that.",
                "This location is recorded, we will as againThis location is recorded, we will as again",
                "A Big Hole",
                "hole")
        }
    else if(old_axisY-axisY<-3){


            autoDialog("Attention!",
                "Is there any street anomaly in current location? We detect a bump. Is it a correct detecting? ",
                "we put this info on the map, thank you.",
                "Sorry for that.",
                "This location is recorded, we will as againThis location is recorded, we will as again",
                "Street Bumps",
                "stone")

    }
        else if(old_axisZ-axisZ>3){


            autoDialog("Attention!",
                "Is there any street anomaly in current location? Please classify this anomaly using buttons ",
                "Thank you.",
                "Sorry for that.",
                "This location is recorded, we will as againThis location is recorded, we will as again",
                null,null,
                )

        }

    }
    fun autoDialog(dlgtitle:kotlin.String,dlgMessage:kotlin.String,yesText:kotlin.String,noText:kotlin.String,remindText:kotlin.String,infoType:kotlin.String?,buttonType:kotlin.String?){
        val builder = AlertDialog.Builder(this)
        builder.setTitle(dlgtitle)
        builder.setMessage(dlgMessage)
//builder.setPositiveButton("OK", DialogInterface.OnClickListener(function = x))

        builder.setPositiveButton("Yes") { dialog, which ->
            if(infoType!=null&& buttonType!=null)
                addInfo(infoType,buttonType)

            Toast.makeText(applicationContext,
                yesText, Toast.LENGTH_SHORT).show()
        }

        builder.setNegativeButton("No") { dialog, which ->
            Toast.makeText(applicationContext,
                noText, Toast.LENGTH_SHORT).show()
        }

        builder.setNeutralButton("Remind me later") { dialog, which ->
            Toast.makeText(applicationContext,
                remindText, Toast.LENGTH_SHORT).show()
        }
        val dlg=builder.create()

        dlg.show();
        val t = Timer()
        t.schedule(object : TimerTask() {
            override fun run() {
                dlg.dismiss() // when the task active then close the dialog
                t.cancel() // also just top the timer thread, otherwise, you may receive a crash report
            }
        }, 5000) // after 2 sec
    }
```