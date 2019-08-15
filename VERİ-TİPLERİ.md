_Sql Server,verileri çeşitli türleri ile saklamak için,veritabanı programcılarına ve kullanıcılarına çeşitli veri tipleri sunmaktadır.Bu veriler metinsel,tarihsel,sayısal ve parasal tipte olacağı gibi,görüntü,XML tabanlı ve kullanıcı tarafından oluşturulmuş(UDDT) tipte de olabilmektedir._

**_Metinsel(String) Veri Tipleri_**
_Sql Server hem ASCII karakter seti,hem de Unicode uluslararası karakter setini kullanır._

_ASCII için char ve varchar veri tipleri kullanılır.Bu verilerin sakladığı her karakter 1 byte büyüklüğündedir ve toplamda 8000 byte,yani 8000 karakter saklamaktadır._
_char,sabit uzunluklu veri kümesi saklayan veri tipidir.Bu veri tipini kullanan bir sütunda,girilecek her veri aynı uzunlukta olmalıdır.Telefon numaraları,buna bir örnek olarak verilebilir._
_varchar,değişken uzunluklı veri kümesi saklayan veri tipidir.Bu veri tipini kullanan bir sütünda,çeşitli uzunluklara sahip veriler bulunabilir.Örnek olarak isim ve soyisimler,mail adresleri verilebilir._
_Unicode için nchar ve nvarhcar veri tipleri kullanılır.Bu verilerin sakladığı her karakter 2 byte büyüklüğündedir ve toplamda 8000 byte,yani 4000 karakter saklamaktadır. _

_nvarchar ve nchar veri tiplerinin görevleri,char ve varchar ile aynıdır.Tek farkı kullanılan karakter formatıdır.Unicode'nin avantajı,uluslararası karakter setini kullanmasından dolayı,dünyada tanımlı olan her alfabeyi içermesidir.Bu verilerin bozulmadan taşınabilirliğini sağlar.Dezavantajı ise,max 8000 byte ile 4000 karakter saklayabilmesidir.Yani ASCII'ye göre yarım miktarda veri kapasitesine sahiptir. _

_Genelde tavsiye edilen,şayet kullanılacak veritabanı global olarak bir çok ülke vatandaşları,ülkeler için kullanılacaksa nvarchar ve nchar,sadece yerel olarak kullanılacaksa char,varchar kullanılmasıdır.Ayrıca ASCII karakter seti ile daha fazla karakter saklama ihtiyacına bağlı olarak Sql Server collation ayarları yaparak,hem ASCII karakter setini kullanıp,hem de taşınabilirlik problemlerinin önüne geçilebilir.Ancak burada dikkat edilmesi gereken,kullanılacak veritabanını kimlerin kullanacağıdır._

**_Çeşitli tanımlama örnekleri_**

_ad char(MAX)-> max 8000 byte,max 8000 sabit uzunluklu karakter saklayabilecek veriler için._
_ad char(20) -> max 20 byte,max 20 sabit uzunluklu karakter saklayabilecek veriler için._

_ad varchar(MAX)-> max 8000 byte,max 8000 sabit uzunluklu karakter saklayabilecek veriler için._
_ad varchar(20) -> max 20 byte,max 20 sabit uzunluklu karakter saklayabilecek veriler için._

_ad nchar(MAX)-> max 8000 byte,max 4000 sabit uzunluklu karakter saklayabilecek veriler için._
_ad nchar(20) -> max 20 byte,max 10 sabit uzunluklu karakter saklayabilecek veriler için._

_nvarchar(MAX)-> max 8000 byte,max 4000 değişken uzunluklu karakter saklayabilecek veriler için._
_nvarchar(20) -> max 20 byte,max 10 değişken uzunluklu karakter saklayabilecek veriler için._

**_Tarihsel(Date) Veri Tipleri_**
_Sql Server tarih ve zaman tipli verileri desteklemek adına tarih ve zamanı içine alan datetime ve sadece tarihi içine alan smalldatetime veri tiplerini sunmaktadır._
_datetime,1 Ocak 1753 ve 31 Aralık 9999 arası tarihleri saklayabilen veri tipidir._
_smalldatetime,1 Ocak 1900 ve 6 Haziran 2079 arası tarihleri saklayabilen veri tipidir._

**_Çeşitli tanımlama örnekleri_**

_tarihvesaat datetime -> 1 Ocak 1753:##:##:##-31 Aralık 9999:##:##:## arası veriler için._
_tarih smalldatetime -> 1 Ocak 1900-6 Haziran 2079 arası veriler için._
_#:saat formatı_
_Parasal(Money) Veri Tipleri_
_Sql Server parasal türde veri saklamak için money ve smallmoney tiplerini sunmaktadır.Bu veriler,virgülden sonra 4 basamağa kadar duyarlı ondalık tipli verilerdir._
_money, 99999999999999,9999,yaklaşık 99 Trilyon ile ,-99999999999999,9999 arası veriler için kullanılır._
_smallmoney,214,748.3648,yaklaşık 214 bin ile ,-214,748.3648 arası veriler için kullanılır._

**_Çeşitli tanımlama örnekleri_**

_para money -> yaklaşık 99 Trilyon büyüklüğüne sahip veriler için._
_para smallmoney -> yaklaşık 214 Bin büyüklüğüne sahip veriler için._
_Sayısal Veri Tipleri_
_Sql Server sayısal veri anlamında,tamsayılar,kayan noktalı sayılar,numerik sayılar ve binary sayılar için destek sağlamaktadır._
_İkili(Binary) veri tipleri_
_1 ve 0'ları temsil eden,ikili tabandaki veri tipleridir.Sabit uzunluklu kullanılan binary ve değişken uzunluklu kullanılan varbinary sunulmaktadır._
_binary,sabit uzunluklu ikili verileri,8000 byte'a kadar alabilen veri tipidir._
_varbinary,değişken uzunluklu ikili verileri 8000 byte'a kadar alabilen veri tipidir._

**_Çeşitli tanımlama örnekleri_**

_bin binary -> 8000 byte,sabit uzunluklu ikili veriler için. _
_bin varbinary -> 8000 byte,değişken uzunluklu ikili veriler için. _
_SELECT CAST (123456 AS BINARY(4)) -> şeklindeki bir tip dönüşümü ile veriler kaydedilebilir._
_Tamsayı(Integer) veri tipleri_
_Tamsayı formatındaki verileri desteklemek adına Sql Server büyüklüklerine göre 4 farklı tamsayı formatı sunmaktadır._
_tinyint,1 byte büyüklüğüne sahip,0-255 arasındaki tam sayı veriler için kullanılır._
_smallint,2 byte büyüklüğüne sahip,+- 32 bin arasındaki tam sayı veriler için kullanılır._
_int,4 byte büyüklüğüne sahip,+- 2 milyar arasındaki tam sayı veriler için kullanılır._
_bigint,8 byte büyüklüğüne sahip,+ 2u63 ile -2u63 arasındaki tam sayı veriler için kullanılır._
_Çeşitli tanımlama örnekleri_

_s tinyint -> 8 bitlik, 0-255 arasındaki mini tamsayılar._
_s smallint -> 16 bitlik, +32,768 ile -32,768 arasındaki küçük tamsayılar._
_s int -> 32 bitlik,  -2,147,483,648 ile 2,147,483,647 arasındaki tamsayılar._
_s bigint -> 64 bitlik, -9,223,372,036,854,775,808 ile +9,223,372,036,854,775,807 arasındaki büyük tamsayılar_

**_Kayan noktalı(Float) veri tipleri_**
_Sql server kayan nokta aritmetiği(floating point aritmetical) için float ve onun maksimum uzunluk değeri ile tanımlanan real veri tipleridir._
_float,4 byte bilgi saklayan float,+-3.4E38 arasında veri saklar.Uzunluk bilgisi 1 ile 24 arasında olup,7 anlamlı basamağa kadar çıkmaktadır._
_real,8 byte bilgi saklayan real,–3.40E + 38 ile -1.18E - 38,arasında olup 15 anlamlı basamağa kadar çıkmaktadır.Float(24)'e tekabül etmektedir._
_Decimal(precision,scale),precision ile anlamlı basamak sayısı ve scale ile de virgülden sonraki kaç basamağın dikkate alınacağını belirten bir veri tipidir.Anlamlı basamak sayısı 1 ile 38 arasında tanımlanabilir.Scale faktörü ise_
_0 <= s <= p_
_ile ilişkiye sahiptir.Precision faktörü bilginin kapasitesi ile alakalı olduğundan aşağıdaki ilişki modeline sahiptir._
_Prec.   Size_
_1  - 9	5_
_10 - 19 9_
_20 - 28 13_
_29 - 38 17_

**_Çeşitli tanımlama örnekleri_**

_ad float -> 4 byte bilgi kapasitesi._
_ad float(20) -> 4 byte bilgi ile 7 anlamlı basamak sayısı._
_ad float(24) -> 8 byte bilgi ile 15 anlamlı basamak sayısı._

_ad real -> 8 byte bilgi kapasitesi._

**_Diğer Veri Tipleri_**

_Sql Server özel amaçlı,herhangi bir kategoriye girmeyen,dil destekli veri tiplerinide sunmaktadır.Bunlar,bit,sql_variant,timestamp ve uniqueidentifier veri tipleridir._
_Herbirinin görevi aşağıda açıklanmaktadır._

_bit,adı üzerinde 1 bitlik veri hücresidir.Bir takım verilerin işaret bilgisini,programcılıktaki bayrak kullanım yaklaşımlarında kullanılabilecek bir veri türüdür._
_sql_variant,text,ntext,image,timestamp ve kendi türünden(sql_variant) veriler haricindeki farklı tüm tipleri saklayabilen değişken yapılı bir veri türüdür._
_timestamp,bir tablo güncellendikçe değeri otomatik olarak 1 artan veri türüdür.Hex formatında yazılır,başlangıç değeri 0x00000000000007D1 gibi rasgele olarak verilir._
_uniqueidentifier,benzersiz 16 byte hex değerindeki bir veri türüdür.Genellikle kayıt sayısının 4 milyarı geçeceği durumlarda veya çeşitli güvenlik sebeblerinden ötürü kullanılmaktadır._

**_Eski moda BLOB veri tipleri_**
_Sql Server tarafından gelecek sürümlerde kaldırılacak olan binary,varbinary,text,ntext,image gibi veriler,sırasıyla,sabit uzunluklu string,değişken uzunluklu string ve resim depolamak için kullanılan tiplerdir.Ancak bir çok sınırlamalarının olması,ve kullanımı daha esnek hem cinslerinin bulunması yüzünden artık eski moda olarak anılmaya başlamıştır.Bu veriler kaydedilmiş yordamlarda,bir takım fonksiyonlarda kullanılamamaktadır. _

_image veri türünün ise bir çok veritabanında performans kaybına neden olduğu göz önüne alındığında BLOB(Binar Large Object) verileri artık terkedilmeye başlamıştır._
_XML Veri Tipleri_
_Sql Server XML'i doğrudan desteklemektedir.Genel itibariyle sık güncellenmeyen tablolarda xml veri türünü kullanmak tavsiye edilir._
_Çeşitli tanımlama örnekleri_

_dosya xml -> XML türünde,alt veriler içerebilecek bir veri._