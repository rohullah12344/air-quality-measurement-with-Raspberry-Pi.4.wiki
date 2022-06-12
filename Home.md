# air-quality-measurement-with-Raspberry-Pi.
## Projeninin Amacı
Projemizde Raspberry Pi 4 ile iç ortamlarda sıcaklık, nem, LPG, CO ve duman gibi hava kalitesi bileşenlerini ölçen sensör verilerinin iot tabanlı platform (Thingspeak) ortamına aktırılması ve Thingspeak ortamında ilgili bileşenlerin deşiğimi gerçek zamanlı olarak izlenmesi amaçlanmaktadır. Önerilen projenin mimarisi şekil 1 de verilmiştir. Burada veriler, sensör platformundan Raspberry pi 4 kart vasistasıyla alınmakladır ve bir internet protokolü yardımıyla wi-fi üzerine Thingspeak ortamına aktarılmaktadır.

![amaclanansistem](https://github.com/rohullah12344/air-quality-measurement-with-Raspberry-Pi.4/blob/main/amaclanansistem.png)

**Şekil 1.** önerilen sistemin mimarisi

## Donanım Hazırlığı:
Proje için gerekli bileşenler şunlardır.  
* Raspberry 4 B model.
* MQ2 gaz sensörü.
* DHT11 nem ve sıcaklık sensörü.
* MCP3008 ADC entegresi.
* Bi-directional logic level converter(TTL).
* 2 tane 10kΩ direnc, Kablolar ve breadboard.

![gerekliaygitlar1](https://github.com/rohullah12344/air-quality-measurement-with-Raspberry-Pi.4/blob/main/gerekliaygitlar1.png).

**Şekil 2:** a. DHT11 sensörü, b. MQ2 sensörü c. seviyesi dönüştürücü (TTL), d. MCP3008, e. Raspberry Pi.

DHT11 sensör sayısal çıkışı olan bir sensördür, bu sensörü kullanarak ortamdaki nem ve sıcaklık değerleri Raspberry pi ile kolay bir şekilde ölçülebilmektedir. MQ2 gaz sensörü ise yapısında analog ve dijital çıkışları bulundurmaktadır. Ortamda sadece gazların varlığı tespit edilmek isteniyorsa bu sensörün dijital çıkışının (DO) kullanılması yeterli olacaktır, ancak havadaki farklı gazların değişimini ölçmek istendiğinde bu sensörün analog çıkışını kullanmamız gerekmektedir. MQ2 gaz sensörü hakkında bilgilere [mq2 datasheet](https://datasheetspdf.com/datasheet/MQ-2.html)ten ve gazların varlığına bağlı olarak analog çıkış gerilimin hesaplanması hazırladığım [PDF](https://github.com/rohullah12344/air-quality-measurement-with-Raspberry-Pi.4/blob/main/pdf.11.pdf) dosyasından okuyabilirsiniz.

Raspberry Pi sadece dijital sinyalleri işleyebilir ve yorumlayabilir, kendi başına analog sinyalleri işleyememektedir. Bunun için MQ2 sensörden alınan analog verileri Raspberry Pi tarafından yönetebilmesi için bir analog dijital dönüştürücüye ihtiyacımız var. ADC olarak MCP3008 entegresi kullanılabilir. Raspberry Pi, MCP3008 kullanarak analog sinyalleri yorumlayabilir. MCP3008 ve MCP3008'nin Raspberry pi ile haberleşmesi hakkında gerekli bilgilere [buradan](https://learn.adafruit.com/raspberry-pi-analog-to-digital-converters/mcp3008) ulaşabilirsiniz. Sensörlerin beslenmesi için Raspberry pi 5v'ten yararlanıyoruz ,5v GPIO'lar için çok fazla bir voltaj olmasından 5V to 3.3v dönüştüren Bi-directional logic level converteri kullanıyoruz.

Devrenin kurumu şekilde 3 verilmiştir. Burada MQ2 gaz sensörü ve DHT11 sensörün beslenmesi Raspberry Pi'nin 5v pinden sağlanmaktır .MCP2008 entegresi,  Raspberry pi ile hızlı haberleşmeyi ve veri aktarımı sağlayabilen SPI portlara sırasıyla şu şekilde bağlayabiliriz.

* VDD (Pin 16) 3.3V'a 
* VREF (Pin 15) 3.3V'a 
* AGND (Pin 14) toprağa 
* CLK (Pin 13) GPIO11'e (Pin 23/SCLK) 
* DOUT (Pin 12) GPIO9'a (Pin 21/MISO) 
* DIN (Pin 11) PIO10'a (Pin 19/MOSI) 
* CS (Pin 10) GPIO8'e (Pin 24/CE0) 
* DGND (Pin 9)  GROUND'a bağlayalım
    
 MCP3008'nın port 0'ı TTL'nin RX0'ına bağlarız. Karşı tarafta, MQ2 sensörünün analog (A0) çıkışı TTL RX1 portuna bağlarız . Ayrıca Raspberry Pi' 3.3V 
 gerilimi TTL'nin  (LV) tarafına  ve 5V  ise (HV) tarafına bağlıyoruz. 
 
 ![devre%20kurumu2](https://github.com/rohullah12344/air-quality-measurement-with-Raspberry-Pi.4/blob/main/devre%20kurumu2.png) ![MCP3008%20Baglanti1](https://github.com/rohullah12344/air-quality-measurement-with-Raspberry-Pi.4/blob/main/MCP3008%20Baglanti1.png)

**Şekil 3.** Devre Kurumu ve MCP3008 entegresinin Raspberry Pi'nin SPI pinlere bağlanması
 
 ## Yazılım Hazırlığı:
 ### Thingspeak Hesabı Oluşturma
 
 Kod yazımına geçmeden önce Thingspeak hesabına ihtiyacımız var. Buradaki https://thingspeak.com/ bağlantıya tıklayarak Thingspeak platformuna geçiş yapıp bir hesap oluştururuz. Hesabı oluşturduktan sonra sisteme giriş yapıyoruz ve NEW Channel tıklayarak kanalımızı oluşturuyoruz.
 
![kanal1](https://github.com/rohullah12344/air-quality-measurement-with-Raspberry-Pi.4/blob/main/kanal1.png)
    
Kanalımıza isim vererek açıklama kısmında isteğe bağlı olarak açıklama yapıyoruz. Field kısmı, veri aktarmak istediğimiz kısımdır. Thingspeak ücretsiz sürümünü kullandığımız için yalnızca 8 parametreye izin verilir. Daha fazla parametremiz varsa, ücretli sürümü kullanarak field sayısını artırabiliriz. Field1, field2, field3, field4 ve field5 kısımları sırasıyla Sıcaklık, nem, LPG, CO ve duman verilerinin aktarılması için ayarlıyoruz.

![chanelsetting](https://github.com/rohullah12344/air-quality-measurement-with-Raspberry-Pi.4/blob/main/chanelsetting.png)

En son olarak “API Keys” sekmesine tıklıyoruz, Thingspeak bize Thingspeak ortamına veri transferi için ‘'Write API key” ve Thingspeak platformundan diğer platformuna veri aktarımı için “Read API key” anahtarları veriyor. ''Write API key” kodlarda kullanmak üzere kopyalayıp kaydediyoruz

![api1](https://github.com/rohullah12344/air-quality-measurement-with-Raspberry-Pi.4/blob/main/api1.png)

 ### Kodlar
 MCP3008 entegresinin Raspberry pi ile haberleşmesini sağlayan ve mq2 sensörden veri alımı ve işleyişiyle ile ilgili kodlar ve açıklamalara [mq.py](https://github.com/rohullah12344/air-quality-measurement-with-Raspberry-Pi.4/commit/528e54b80b78dd283d75135a06592d016f484d3f) çalışmadan ulaşılabilir. mq2.py dosyasında hesaplanan gazlar dışında diğer gazların değişimini incelemek isteyenler [mq2 datasheet](https://datasheetspdf.com/datasheet/MQ-2.html)ta log formunda verilen gazların karakteristik eğrisinin x ve y konumlarını ve eğrinin eğimi [WebPlotDigitizer](https://automeris.io/WebPlotDigitizer/) kullanarak bulabilirler ve seçilen gaza bağlı olarak kodları değiştirebilirler.

Aşağıda verilen, Thonny IDE kullanılarak yazılmış Python program kodu ile ortamın sıcaklık ve nem değerleri, LPG, CO ve duman değişimlerinin ekrana yazdırılması ve bahsi geçen bileşenlerin verilerini Thingspeak ortamına aktarılması sağlanmaktadır.

![kodd](https://github.com/rohullah12344/air-quality-measurement-with-Raspberry-Pi.4/blob/main/kodd.png)

#### Kodlarla ilgili bazı açıklamalar:
* `from mq import *` ile mq2 gaz sensörün analog çıkışından alınan verilere bağlı olarak kalibrasyon işlemi ve ortamdaki LPG,CO ve dumanı oranı PPM cinsinden hesaplayan dosya çağırılmaktadır.`from urllib.request import urlopen` ile Thingspeak ortamına veri aktarılması için gerekli kütüphane  çağrılmaktadır.`1import RPi.GPIO as GPIO` ile Raspberry GPIO import ediliyor. `import dht11`  DHT için ilgili kütüphane çağrılmaktadır. `import time` ile zaman fonksiyonu import edilir. `GPIO.setwarnings(False)` ile GPIO hata verme uyarısı pasif edilir. `GPIO.setmode(GPIO.BCM)` ile GPIO konfigürasyonu BCM formatında ayarlanıyor. `sensor = dht11.DHT11(pin=14)` ile Raspberry 14’cu pini ile sıcaklık ve nem verileri alımı  gerçekleştirilir. `API = "X6UBWOZQPCJ31REM"` oluşturduğumuz  Thingspeak  `Writ key` yaziyoruz ve `URL = "https://api.thingspeak.com/update?api_key={}".format(API)` ile verilen API anahtarı ile Thingspeak ortamına veri aktarımı için URL oluşturuyoruz.
* Aşağıdaki kodlar ile  Sonsuz döngü içerisinde  sıcaklık ve nem değerleri okunur ve mq2.py dosyasında MQ2 kalibrasyon işlemi ve  LPG,CO ve duman hesaplanması MQ() fonksiyonu ile yapılır ve ekranı yazdırılır.

    `try:

      print("Press CTRL+C to abort.")

      mq = MQ();

      while True:

       result =sensor.read()

        if result.is_valid():

            perc = mq.MQPercentage()

            print("Sıcaklık:{}C  Nem:{}%  LPG:{}pmm  CO:{}pmm  Duman:{}pmm ".format(result.temperature,result.humidity,perc["GAS_LPG"], perc["CO"], perc["SMOKE"]))`

* Ayarladığımız URL ile Thingspeak Channel  kısmında oluşturduğumuz alanlara(field) her 15s içeresinde veri transferi  aşağıdaki kod ile gerçekleştiriyoruz.

            `thingspeakHttp =URL + "&field1={}&field2={}&field3={}&field4={}&field5={}".format(result.temperature,result.humidity,perc["GAS_LPG"], 
            perc["CO"], perc["SMOKE"])
            conn = urlopen(thingspeakHttp)  
            time.sleep(15)`

* En son olarak sistemde hata  veya açık devre var ise  çalışması aşağıdaki kod ile sonlandırılır.

      `except:

      print("\nSonlandirildi")

      GPIO.cleanup()` 

### Test ve sonuçlar

Kodu çalıştırmadan önce gerekli kütüphaneleri yüklememiz gerekmektedir. DHT11 sensör kütüphanesi şu kod ile indiriyoruz

 `git clone https://github.com/adafruit/Adafruit_Python_DHT.git && cd Adafruit_Python_DHT`

MCP3008 entegresi kütüphanesini aşağıdaki komut ile kuruyoruz.

 `sudo apt-get install -y python3-dev`

Thingspeak kütüphanesini aşağıdaki komutular kullanarak kuruyoruz.

   `pip3 install Thingspeak`.
   `pip3 install urllib3`.

 son olarak Raspberry pi ‘nin MCP3008 entegresi ile haberleşmeyi sağlamamız için Raspberry pi SPI protokolü aktive hale getiriyoruz.

![spi](https://github.com/rohullah12344/air-quality-measurement-with-Raspberry-Pi.4/blob/main/spi.png)

projemizin çalıştırılması için  Github 'da saklanan kodumuzu terminal üzerine aşağıdaki komut yazarak indiriyoruz

`git clone https://github.com/rohullah12344/air-quality-measurement-with-Raspberry-Pi.4`  

 `cd air-quality-measurement-with-Raspberry-Pi.4 $`\` 

DHT11 sensörü için indirdiğimiz Adafruit_Python_DHT klasör içeresinden dht11 dosyasını kopyalayıp air-quality-measurement-with-Raspberry-Pi.4 klasörün içeresine  atıyoruz ve kodumuzu çalıştırıyoruz.

 ` rr@raspberrypi:~/air-quality-measurement-with-Raspberry-Pi.4 $ sudo python3 hava.py`

![sonucc](https://github.com/rohullah12344/air-quality-measurement-with-Raspberry-Pi.4/blob/main/sonucc.png)

![sonuclar](https://github.com/rohullah12344/air-quality-measurement-with-Raspberry-Pi.4/blob/main/sonuclar.png)


>**Not:**
Projenin çalışabilmesi için air-quality-measurement-with-Raspberry-Pi.4  klasör içerisinde  dht11 dosyasının olması gerekiyor, bunun için Adafruit_Python_DHT klasöründen  dht111 dosyasını  kopyalayıp air-quality-measurement-with-Raspberry-Pi.4 klasörüne atmamız lazım , aksi halde kodlarımız hata verecektir!.
