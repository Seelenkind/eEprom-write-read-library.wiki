Kısa bir süre önce kendi kütüphanemizi oluşturma konusuna değinmiştim. 
İlk kütüphanemizi başarılı bir şekilde Ultrasonic sensör fonksiyonu ile oluşturduktan sonra düşündüm
daha yararlı ve kullanışlı bir kütüphane oluşturayım dedim. 
Arduino projelerimizde en büyük sıkıntılardan birisi, Arduino donar kalırsa veya güç kaynağı gidip gelirse 
mevcut önemli verilerin silinmiş olması ve elde edilen önemli sensör verilerinin kaybolması. 
Bunun için önemli verileri arasıra biryerlere kayıt etme ihtiyacımız doğar.
İşte bunun için Arduino içerisinde 1024 Byte büyüklüğünde güç kaybı olsa da içindeki verileri saklayabileceği bir yer bulunmaktadır. >> EEPROM
 
Bu kısıtlı alana veri yazıp okumak için her ne kadar Arduino IDE ile bir kütüphane bulunsa da bu kütüphane çok kullanışlı değildir. 
1 Byte yazıp okumak her ne kadar basit olsa da işin içine int, long, float, String gibi değişkenler girince kendi yazdığımız fonksiyonları kullanmamız gerekmektedir. İşte bu fonksiyonları bir kütüphanede toparladım. 
zip dosyasını indirip kütüphane ekleme yoluyla IDE'ye ekledikten sonra kod yazarken yapmamız gereken şeyler sırasıyla şöyledir:
#include <eEprom.h> ile kodumuza dahil etmek
void setuptan önce ismini kendimizin belirleyeceği bir Object oluşturmak.
Ben eprom ismini kullandım. 
eEprom eprom;

bundan sonra yapmamız gereken şey EEPROM'a yazmak istediğimiz değişken tipine göre metodları oluşturduğumuz Object ismi ile birlikte çağırıp verileri fonksiyona (Metod'a) aktarmak. Örneğin 
eprom.floatWrite(adres, 4567.34f);
daha sonra bu yazdığımız veriyi okumak için 
float kayitliveri1;
kayitliveri1 = eprom.floatRead(adres); 
ile okumak gerisini kütüphane halledecektir. 

EEPROMA veri kayıt edip okurken dikkat edilecek konular. 
1.    0-1023 arası sınırlı kayıt yeri adresini yazarken de okurken de biz belirleyeceğiz ve bunu fonksiyona ileteceğiz. Örneğin:
      eprom.longintWrite(577, -76534322);

      long longveri;

      longveri = eprom.longintRead(577);

2.    Kayıt edeceğimiz değişken tipine göre verilerimiz EEPROM'da farklı sayıda yer kaplayacaklardır. Eğer çokça veri kayıt edip okuyacaksak adres hesaplamasını biz yapacağız ve kodumuzda göz önünde bulunduracağız. 
Byte türünden bir veri 1 Byte yer kaplayacaktır .
int türünden bir veri 2 Byte yer kaplayacaktır 
long türünden bir veri 4 Byte yer kaplayacaktır 
float türünden bir veri 4 Byte yer kaplayacaktır 
String türünden bir veri string uzunluğu kadar Byte yer kaplayacaktır 

örneğin eprom.longintWrite(112,875643); ile 112 numaralı adresten başlayarak bir değişken içeriğini kayıt edeceksek bundan sonraki kayıt edeceğimiz veri adresi 112+4 = 116 olmalı 
yani eprom.floatWrite(116,6543.67f);
yoksa bir önceki verinin üzerine kayıt etmiş oluruz. 

String tipinden bir veri kayıt ettiğimizde String üzerine \0 için 1 daha eklememiz gerekecektir. 
eprom.stringWrite(277,"merhaba"); burada merhaba 7 Byte+1 yani 8 Byte yer kaplayacaktır ve bir sonraki verimizi 277+8 = 285'ten itibaren kayıt etmemiz gerekecektir. 
EEPROM için kayıt edebileceğimiz en sonuncu adres 1023 olacağı için 1020 adresine bir long / float yada 2 harften daha uzun String tipinden veri kayıt etmemiz mümkün olmayacaktır. 

Arduino float hesaplaması çok ta detaylı olmadığı için yazarken ve okurken hatalı değerler elde edebilirisniz 
ben 999999.49f ve 9999999.00 ile maksimum değerler ile başarılı bir şekilde denedim. 

.ino dosyasında birer adet örnek içeren kod mevcuttur. 

EEPROM kayıt işlemini oldukça seyrek ve gerçekten lazım olduğunda yapmalı. Flaş belleklerin hepsinde bulunan belirli sayıda yazma / okuma işleminden sonra bozulma hastalığı EEPROM için de geçerlidir. Void loop() içerisinde kullanacak olursanız çok kısa sürede EEPROMUN bozulmasını sağlamış olursunuz. 

Zevkli projeler.


 

