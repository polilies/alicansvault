AWS [[Api Gateway]] Rest gibi http isteklerini karsilayan ve backendde tasarima gore sekillenmis [[lambda]] fonksiyonlarina yonlendiren aws componentidir. bir nevi [[fastapi]] ile yazilmis Rest arayuzu gibi dusunebiliriz. ancak apigateway'in serverless calisir. kullandikca öde mekanizmasi ile fiyatlandirilir. 
|HTTP isteği|Çalıştırılacak backend|
|---|---|
|`GET /orders/{id}`|Sipariş sorgulayan Lambda|
|`POST /orders`|Sipariş oluşturan Lambda|
|`DELETE /orders/{id}`|Sipariş silen Lambda|

