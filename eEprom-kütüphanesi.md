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

bundan sonra yapmamız gerek şey EEPROM'a yazmak istediğimiz değişken tipine göre metodları oluşturduğumuz Object ismi ile birlikte çağırıp verileri fonksiyona (Metod'a) aktarmak. Örneğin 
eprom.floatWrite(adres, 4567.34f);
daha sonra bu yazdığımız veriyi okumak için 
float kayitliveri1;
kayitliveri1 = eprom.floatRead(adres); 
ile okumak gerisini kütüphane halledecektir. 

EEPROMA veri kayıt edip okurken dikkat edilecek konular. 
1.    0-1023 arası sınırlı kayıt yeri adresini yazarken de okurken de biz belirleyeceğiz ve bunu fonksiyona ileteceğiz. Örneğin:
      longWrite(577, -76534322);

      long longveri;

      longveri = longRead(577);


 

