Not: lokal de yer alan aws profillerinde ozellikle sso girislerinde profile gecici süreli giris token lari saglanmakta. ornegin 1 günlük. Buna karsin ayni kimligi kullanmasina ragmen farkli profillerde giris yapildiginda dogal olarak ilgili profile gecici token yerlestirilmekte ve bu context de tanimli profil degil ise bir conflict olusturarak aşagıdaki hataya sebebiyet vermekte. 
	Credentials were refreshed, but the refreshed credentials are still expired.
Unable to connect to the server: getting credentials: exec: executable aws failed with exit code 255
aşagidaki scriptler ile de erisim kaldirilarak yeni profile aktarilabilmekte. 
unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN AWS_SECURITY_TOKEN AWS_CREDENTIAL_EXPIRATION
aws sts get-caller-identity --profile inavitas-new

* 