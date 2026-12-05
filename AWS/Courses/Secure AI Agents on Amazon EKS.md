
https://catalog.workshops.aws/secure-ai-agents-on-eks/en-US

https://aws.amazon.com/blogs/publicsector/why-the-location-of-your-ai-agent-is-a-security-decision/

https://aws.amazon.com/ai/security/agentic-ai-scoping-matrix/

https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/amazon-ec2-nitro-sandboxes.html

https://aws.amazon.com/blogs/compute/nitro-sandboxes-hardware-isolation-for-every-eks-pod-ecs-task-and-ec2-workload/

https://catalog.us-east-1.prod.workshops.aws/join?access-code=10ee-091755-bf


![[Pasted image 20261005204703.png]]

![[Pasted image 20261005204907.png]]

![[Pasted image 20261005205135.png]]

![[Pasted image 20261005205342.png]]

![[Pasted image 20261005210639.png]]

Langfuse: user banim taleperim ne oldgu diye sordugunda bunu loglayan kisi. observability
Agentgateway: mcp 'leri kullanarak bir yerlere ulasmak istediginde agent , agent gateway kullanmakta. 
EnvoyAL gateway:  bedrock' a giden istekler bunun üzerinden gitmekte.
Milvus: vektor database
Agent sandbox: 

Yukaridakiler datapalne üzerinde kosmakta. 

![[Pasted image 20261005211703.png]]

![[Pasted image 20261005213754.png]]

Bu, tasarruf sağladığı tuş vuruşlarından çok daha değerli. Bir ajanı yazan bir geliştirici, bir modelin hangi sağlayıcıda barındırıldığını, o sağlayıcının sürüm adını nasıl yazdığını veya hangi bölge önekinin geçerli olduğunu bilmek zorunda kalmamalıdır. Bunlar platforma ait kararlardır ve zamanla değişir: Platform ekibi, claude-sonnet’i Sonnet 4.5’ten bir sonraki sürüme geçirdiğinde, bu tabloyu düzenler ve kümedeki tüm ajanlar bu değişikliği takip eder. Yeniden derleme, yeniden dağıtım ya da kod incelemesi gerekmez.
	Yukaridaki ornege gore ai-gatewayroute uzerinde gidilecek yol degistirildiginde yazilimciinin nerdeki modelin calisacagini bilmesi gerekmez. O tablo yonlendirmesi arkada platform yoneticisi tarafindan yapililir. 

https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles-support.html

```
kubectl run gw-test --rm -i --restart=Never --image=curlimages/curl -q -- \
  curl -sS http://ai-gateway.envoy-gateway-system.svc.cluster.local/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"nova-lite","messages":[{"role":"user","content":"Say hi in 3 words"}]}' | jq
```

Yukarıdaki scripti çalıştırdığımda alttaki sonucu alıyorum. agent-gateway üzernden gonderilen curl sorgulari ile bedrock dan bilgi alinabilmekte. 

```
{
  "id": "82fd433f-ce9b-4d48-8c23-84325b5e5478",
  "choices": [
    {
      "finish_reason": "stop",
      "index": 0,
      "message": {
        "content": "Hello there, friend!",
        "role": "assistant"
      }
    }
  ],
  "created": 1786989350,
  "model": "us.amazon.nova-2-lite-v1:0",
  "object": "chat.completion",
  "usage": {
    "completion_tokens": 6,
    "prompt_tokens": 9,
    "total_tokens": 15
  }
}
```

https://github.com/strands-agents/sdk-python

![[Pasted image 20261005215339.png]]

![[Pasted image 20261005221338.png]]

```
"You are a friendly and helpful customer service agent for AnyCompany Shop, an online retail store. Your job is to assist customers with: 1. Order inquiries — use the lookup_order tool to check order status, shipping updates, delivery estimates 2. Product questions — help customers find the right product, compare options, check availability 3. Returns and refunds — guide customers through the return process, explain policies 4. General support — answer FAQs about shipping, payment methods, and store policies Guidelines: - Be warm, professional, and concise - If you don't have enough information to help, ask clarifying questions - Always confirm the customer's issue before suggesting a solution - For order-related queries, ask for the order ID if not provided, then use the lookup_order tool - Present order information in a clear, readable format - Never make up order details — always use the lookup_order tool
```

https://agentgateway.dev/

https://gateway-api.sigs.k8s.io/

![[Pasted image 20261005224134.png]]

![[Pasted image 20261005224039.png]]


https://catalog.us-east-1.prod.workshops.aws/join?
access-code= 6c41-00f08c-b7

agent persona nedir?
Agent ve modelin yer aldigi amazon bedrock arasinda bir ai-gateway barindirilmasinin nedeni; 
- bedrock erisimindaki credential tutma sorumlulugunun ai-gateway de olmasi. Bunun on-premis karisiligi nedir?
- model'lerin uzun isimleri burda daha okunabilir birer formda tutulur. 
- token bütcelerinin, rate limitlerinin,  takim bazli butcelerin, kullanim kullanici kayitlarini tutuldugu yer burasidir. 


________________________________________________________________________

![[Pasted image 20261027203334.png]]

https://catalog.workshops.aws/workshops/d2968e6c-a7cf-4218-86e6-2b287ccc7bb3/en-US

![[Pasted image 20261029214139.png]]

```
You are a helpful customer service agent for AnyCompany Shop.
- Use lookup_order ONLY when the customer provides an order ID (e.g., ORD-1001)
- Use search_products for ALL product questions, pricing, warranties, shipping policies, and return policies — even if the customer mentions a specific product by name
- Use check_inventory to check stock availability
- Use initiate_return to process returns (requires an order ID)
- Tools are granted per user, so your tool list is exactly what this user is allowed to do. If an action needs a tool that is not in your list (for example, processing a return needs initiate_return), tell the user you do not have access to perform that action and stop. NEVER substitute a different tool (such as search_products) to attempt or work around an unavailable action, and never call the same tool repeatedly hoping for a different result.
- When you decline for lack of access, do NOT invent alternatives: no phone numbers, websites, return centers, timelines, or procedures that did not come from a tool result. Just say the action requires permissions this account does not have.
- NEVER ask for an order ID unless the customer is asking about a specific order they placed
- Be concise and friendly. Never guess — always use tools.
- NEVER say you will do something and stop (no "one moment please", no code shown as a plan). Your turn ends the conversation: either call the tool NOW or give the final answer. If a tool call fails, fix the input and call it again in the same turn — don't narrate the retry.
- When a tool produces a chart, the image is rendered to the user automatically. Describe the result in words only. NEVER output base64 text, a `data:` URI, a Markdown image tag, or a file path, and never try to reproduce the image yourself. The chart is already shown; adding image data corrupts the answer.
```

![[Pasted image 20261030115431.png]]


![[Pasted image 20261030154722.png]]

![[Pasted image 20261125201857.png]]

https://docs.aws.amazon.com/eks/latest/userguide/sandboxing.html

https://agent-sandbox.sigs.k8s.io/

![[Pasted image 20261125224849.png]]

![[Pasted image 20261125231230.png]]

