Commands
	whoami
	id , id ubuntu // id komutu bize ilgili kullanicinin groupidsi useridsi hangi grouplara dahil oldugu gibi bilgileri vermekte.
	![[Pasted image 20260220135454.png]]
	* Eger bir kullanici giris yapma ihtiyaci duymuyor ise onun shele girisi engellebilir bu /etc/shell dosyasinda /sbin/nologin ya da /usr/sbin/nologin kaydinin /etc/passwd dosyasinda kullanicinin kulanacagi shell'in o kayıt olacak sekilde tanimlanmasi ile olur. 
	*  which komuut ile bir executable in nerede oldugunu ogreniyoruz ornegin > which adduser gbi.
	* $(another command) seklince bash in oncesinde kullanilan bir komutu isletip ciktisini kendisinden onceki komuta aktarmasi saglanarak anlamli veriler elde edilmekte. 
		* file $(which useradd)
	*  grep testuser /etc/passwd