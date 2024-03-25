##Bu Klavuz daha önce Dusk Itn çalıştırmış, silmemiş ve Nocturne versiyonuna geçmek isteyenler içindir.


ITN'den Nocturne'a geçiş yapmak için yükleyicimizin en son sürümünü indirin
    
    curl --proto '=https' --tlsv1.2 -sSfL https://github.com/dusk-network/node-installer/releases/download/v0.2.0/node-installer.sh | sudo sh
sorun yoksa devam
Aşağıdaki komutları ayrı ayrı giriniz

    ruskreset

    service rusk start

    rusk-wallet stake-info --reward
Şimdi reward kısmınız 0 görünüyorsa, https://discord.com/channels/@me/1209421660092895273 linkinden gidip Dusk Testnet Faucet botunu bulun. 
Arama kısmına yazabilirsiniz. Bulunca bir insanmış gibi üzerine sağ tıklayıp, alttaki mesaj kısmına !dusk yazıp gönderin. 

![image](https://github.com/Madmin27/Dusk-Node/assets/94014225/76b335da-dcb9-413d-b717-5ed04d4a6084)

Size cüzdan adresinizi soracak yazarsınız. 5 dk sonra webdn cüzdan adresinizdeki bakiyeyi kontrol edin.
Gelmişse devam aşağıdaki komutu girin
    rusk-wallet withdraw
Yukarıdaki komutu girdiğinizde birşey çıkmayabilir, bende de çıkmadı.
Toplam bakiyenizi web sitenizden kontrol edin ve 5 aşağısını stake edin.
    rusk-wallet stake --amt <bakiyeniz-5>

![image](https://github.com/Madmin27/Dusk-Node/assets/94014225/7e0fa98c-2656-47a3-a246-b760bd226268)

Kolay gelsin


