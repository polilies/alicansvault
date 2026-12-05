04.11.2026

Workshop Login: https://catalog.us-east-1.prod.workshops.aws/join?access-code=
0451-0502c5-2b

https://catalog.workshops.aws/workshops/6d4c8211-decb-4c20-932a-4de228ef152e/en-US


![[Pasted image 20261104205559.png]]


![[Pasted image 20261104205816.png]]

![[Pasted image 20261104205922.png]]

![[Pasted image 20261104210016.png]]

Have a workload you're thinking about modernizing, or one already in flight and hitting friction? Book a free 15-minute session with our team. We'll dig into your specific use case, help you figure out the fastest path forward, and if it makes sense, get you set up with PoC and Kiro credits to start validating.

Book here: https://amazon.zoom.us/zbook/d/dypusa7r/lambda-microvms-15-mins-with-aws-specialists

https://serverlessland.com/patterns
https://github.com/aws-samples/serverless-patterns

https://docs.aws.amazon.com/lambda/latest/dg/durable-functions.html

![[Pasted image 20261105145520.png]]

İnceleme, yalnızca incelenecek bir çekme isteği olduğunda çalışır ve MikroVM sadece o tek iş için mevcuttur. Hiçbir şey atıl durumda kalmaz — incelemeler arasında masrafı karşılanacak ya da yamalanması gereken bir sunucu yoktur ve her inceleme aynı temiz, anlık görüntüsü alınmış imajdan başlar; bu sayede bir çalıştırma, bir sonrakini etkileyecek bir durum bırakamaz. Aracı, kodunuz üzerinde güvenilir olmayan, model tarafından oluşturulan eylemleri yürütür; bu nedenle onu iş başına bir MicroVM’ye yerleştirmek, etki alanını sınırlar: kod veya aracı hatalı davranırsa bile, bu durum iş bittiğinde kaldırılan tek kullanımlık bir sanal alana sınırlı kalır. Ayrıca, bunu bir Lambda kalıcı işlevi koordine ettiği için, akış, aracı çalışırken askıya alınabilir ve geri çağırma sırasında devam edebilir; bu sayede tüm süre boyunca hesaplama gücü tutulmaz (veya faturalandırılmaz).

