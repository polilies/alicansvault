%% ToDoList %%
- Sunucu ve kaynaklar 
	- Proxy(2cpu x 4 ram) (DMZ networkünde yerlesik)
		- Bu makinenin DMZ networkü dedigimiz işletme networkündan ayri bir alanda yer almasini güvenlik gerekcesiyle talep ediyoruz. Buradaki amac her makinenin ayri ayri güncelleme, image cekme amaciyla  internet ortamina erismesi yerine, bu makine üzerinden gidilerek saldiri alanini ve doğrudan teması daraltmak.  
	- Management (8 cpu x 32 ram) 
		- Hali hazirda management makinemiz 4cpu x 8 ram kapasitesinde. Sistemimizin temeli olan imagelari her seferinde yeniden indirmek yerine Harbor dedigimiz image deposunu management makinesinde tutmak istiyoruz. Boylelikle gereksinim halinde yine her makinenin internete cikmasi engellenmis olacak. Bu ihtiyac icin de kapasite artısına ihtiyac duyuyoruz.  
	- Monitoring(4cpu x 16ram)
		- Daha once isterler arasinda yer almasa da sistemin, özellikle icerdeki servislerin saglıklı calistigini takip edebilmek adina ihtiyac duyuyoruz. Boylelikle onleyici bakim ve kesinti sürelerini azaltabiliyoruz. 
- sanal IP (4 adet)
	- 4 adet reserve IP'ye ihtiyac duymaktayiz. Bunlar DNS yonlendirmeleri sonucunda arayuz erisimleri ve cluster yonetimi amacli kullanilacak. son makine IP si olan 172.26.28.69 IP'sinde devamla ilerleyebilirz müsaitlik varsa. 
- Domain ve sertifika kullanimi (*.oedas.com.tr)
	- Toplantida arayuz erisimimiz icin taleptahmin.oedas.com.tr fqdn'inini kullanabilecegimizi gorustuk. Bunun otesinde sistem icinde yonetimsel amacla kullandigimiz aryuzlerimize de erisim icin oedas.com.tr domainini kullanabiliriz. ornek olarak inavitas-rancher.oedas.com.tr gibi. sertifika mizin wildcard domain'i desteklemesi gerekmekte. 
	  Alternatif olarak uygun bulunup dns yonlendirmelerine dahil edilebilirse *.inavitas.internal gibi kendi domainimizi de üretebiliriz yonetimsel arayuz erisimleri icin.
- NTP sunucusu
	- Sunucu saatleri icin bir ntp sunucusuna ihtiyacimiz soz konusu. 

### Open
- [ ]  bunu listeye ekleyelim

### Completed
- [x]  bu tamamlandi.