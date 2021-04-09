### Lite Paper
V0.1 – Work in Progress

------------
### Özet
**FoxQL** yeni bir merkezi olmayan veri paylaşım yöntemidir. Merkezi olmayan uygulamaların kurulum ve kullanım karmaşıklığı nedeniyle gerçek kullanıcıya ulaşmada ki zorlukların tamamen önüne geçmeyi ve maliyeti sıfırlanmış uygulamalar geliştirilebilmesini amaçlar. Altyapısında  **WebRTC** kullanılmıştır. FoxQL ağı bir **blockchain** ağı değildir. 

Metin türünde ki her türlü verinin saklanması ve işlenmesi için uygundur.  Verilerin doğruluğuna sonuç havuzunda bulunan dokümanların kaç farklı düğümden kaç adet geldiğine bakarak anlamaya çalışır. **foxql.com** sistemin genel olarak hangi amaçlar ile kullanılabileceğini, ne kadar ölçeklenebilir olduğunu kanıtlayabilmek için şeffaflıkla geliştirilir. Hedefimiz web uygulamalarının çok ucuza hızlı bir şekilde hayata geçebilmelerini sağlamak.

------------

### Giriş
Sosyal medya eskiden özgürlüğün kalesiydi. Bir şeyler paylaşırken çok fazla düşünmek zorunda değildik. Günümüzde düşüncelerimizi olduğu gibi paylaşmak avukatların yolunu tutmamız için yeterli bir sebep. İşte  **foxql.com** temelde bu problemi çözmeye odaklanıyor. Bunu yaparken sorunun temeline iniyor ve anonimlik konusunu farklı bir biçimde ele alıyoruz.
Ayrıca sorunu çözerken yeni yaklaşımlar deneyip bunları sektöre kazandırmayı hedefliyoruz.

### Nasıl çalışır?
İşin arkasında biraz **WebRTC** biraz **WebSocket** var. Normal şartlarda webrtc ses ve görüntü aktarımı için kullanılan bir **Google** teknolojisi.  

Bu teknoloji seçimini son kullanıcıya kolay ulaşabilmek için tercih ettik. Çünkü hiç bir kuruluma ihtiyaç yok. Sadece güncel bir internet tarayıcısı o kadar! Ayrıca içeriklerin nereden ve kim tarafından paylaşıldığına dair bir veri kaydetmiyoruz bu sizi değil **İçeriği anonim** kılarak problemi kökünden çözüyor. Ayrıca foxql ekosistemi istemli olarak içerik bazında dışarıdan müdahaleye açık bırakılmıştır. Bu cümleden **korkmanıza gerek yok** çünkü kullanıcılar üzerinden paylaşımların sorumluluğunu tamamen almak için en iyi yöntem buydu.

İçerikler herhangi bir kullanıcı tarafından değiştirilebilir ancak consensus her zaman sorgu sonuç kümesinde bulunan en **ağır** (En çok teslim edilen) dokümanı size gösterir. Ayrıca içerikleri otomatik olarak arayüz bazında sansürler.

Arayüz bazında içerikler sansürlenmesine rağmen herhangi bir foxql kullanıcısı canı isterse sansürsüz bir **foxql uygulaması** başlatabilir ve topluluğun kullanımına açabilir.

### Ölçeklenebilirlik
WebRTC çok hızlı ve ucuz bir teknoloji olmasına rağmen çok fazla bağlantı açmak uygulamanın ölçeklenebilirliği ve performans konusunda problem çıkartmakta.  Merkezi olmayan uygulamalar genellikle **Mesh** topolojisini kullandıkları için **WebRTC**'nin kullanımı çok fazla kullanıcısı olabilecek bir proje için zorlu bir tercih. Bu yüzden düğümler birbirlerine bağlanmadan önce bazı şartları karşılamak zorundalar.

Küçük bir örnek ile açıklamak gerekirse.

Arama kutusuna "foxql" yazıp aratırsanız ilk olarak sinyal sunucusuna sorgu paketi iletilir. Sinyal sunucusu bunu tüm kullanıcılara broadcast eder.
Daha sonra tüm kullanıcılar önceden belirlenmiş olan timeout süresince kendi veritabanların da "foxql" terimini arar.  Verilen süre içinde başarılı bir şekilde cevap üreten kullanıcılar ile webrtc bağlantısı başlatılır. Bu sayede ne kadar kullanıcı olursa olsun her zaman belirli sayıda kullanıcı ile bağlantı başlatılır.


------------



### FoxQLToken (FQL)
FoxQL ekosistemi içinde kullanılacak kripto para birimi. **Tron** ağı kullanılarak oluşturulmuştur.

#### Kullanım alanı?
İlk etapta kullanıcıları ağ üzerinde tutmaya teşvik etmek ve ağ üzerinde bulunan verilerin güvenilirliğini sağlamak için kullanılacak. **FoxQL** rastgele belirlediği saatlerde her gün bir kez token dağıtımı gerçekleştirecek.

### Yol haritası
Daha sonra açıklanacak.


### Ekip

| İsim  | Hakkında  | Bağlantılar |
| ------------ | ------------ | ----- |
|  Bora Erdinç Özer | Projenin ana geliştiricisi, 24 yaşında.  Extenship isimli bir firmadan iki yıldır amazon ile entegre çalışan ürünler geliştiriyor.  | [Linkedin](https://www.linkedin.com/in/bora-erdin%C3%A7-%C3%B6zer-213a12134/ "Linkedin")  [Twitter](https://twitter.com/boraerdincozer "Twitter")|
