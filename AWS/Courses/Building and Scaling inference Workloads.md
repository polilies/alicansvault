modeller gpu based host üzerine yerlesmeli

https://catalog.workshops.aws/genai-on-eks/en-US/50-getting-started/01-self-paced

 https://catalog.us-east-1.prod.workshops.aws/join?
 access-code=de5c-057fad-28

Could you please help me to understand cost factor  b/w Agentcore runtime vs EKS ..Amazon Bedrock AgentCore Runtime can be 20% to 30% cheaper than EKS?
	There are a few things to consider between AgentCore Runtime and EKS. AgentCore you pay for the running hours (vCPU-hour) while EKS, your workloads is always running (pod). That’s on the compute side… AgentCore Runtime is a compute host (it hosts the agent) while the inference is done outside (Bedrock, OpenAI and so on) while on EKS, as you are going to see, we are doing inference directly on EKS pods, hence we need powerful GPU-based instances which are usually expensive. Of course, you can just host the agent on a small pod and use an external LLM for the sake of inference and avoid GPU-based instances too. It’s a bit complicate to establish a rule of thumb that AgentCore will always be cheaper, but I hope that clarifies what’s involved in comparing AgentCore Runtime vs EKS.
Workshop Name : Generative AI on EKS

kubectl patch ingressclassparams alb --type=merge -p "{\"spec\":{\"inboundCIDRs\":[\"${MY_IP}/32\"]}}"

ingressclassparams nedir, k get ingressclassparams alb -o yaml bana izin vermedi. 

![[Pasted image 20261020095701.png]]


Which node-pool it works on.
# Check the model download job
kubectl get job model-download -o wide
kubectl get pod -l job-name=model-download -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.nodeName}{"\n"}{end}' | while read pod node; do
  echo "Pod: $pod -> Node: $node ($(kubectl get node $node -o jsonpath='{.metadata.labels.karpenter\.sh/nodepool}' 2>/dev/null || echo 'general-purpose'))"
done

Seekable OCI nedir? 2025 den bari eks automode da default da paralel indirmenin acik oldugu soyleniyor. 

This configuration significantly improves container startup times for large ML images (often 5-20GB) by using SOCI's parallel pull and unpack operations on the high-performance NVMe storage that's automatically available on GPU instances. https://aws.amazon.com/blogs/containers/introducing-seekable-oci-parallel-pull-mode-for-amazon-eks/

Bottlerocket OS neden EKS automode da kullanilmakta?

![[Pasted image 20261020101009.png]]

supported CUDA version nedir?

Strands agents?

https://github.com/vllm-project/vllm 
https://blog.vllm.ai/2024/09/05/perf-update.html

model dosyalari s3 de tutulmakta. 
![[Pasted image 20261020102635.png]]

Model s3 de bir yolun altinda tutulmakta. 
? Run:ai Model Streamer nedir? nasil bir container. s3 den modeli alip deploy edilmesini nasil saglamakta. 

Open WebUI (modeller icin) nedir? modeller icin bir web arayuzu. docker image'i mevcut. deploy edilebilmekte. LLM modelinin serve edildigi endpoint'in verilmesi yeterli. 
![[Pasted image 20261020105907.png]]


https://github.com/NVIDIA/dcgm-exporter
gpu node'larindan gpu metriklerini cekebilmek icin yukaridqaki nvidia dcgm-exporter'a ihtiyac vardir. 

## Agents
https://strandsagents.com/
![[Pasted image 20261020113116.png]]

![[Pasted image 20261020113228.png]]

![[Pasted image 20261020113252.png]]

strands agent 'i neden build edip repoya push luyoruz. 
Diger opensource agent sdk's LangChain, CrewAI

Open WebUI modellere erisim icin arayuz sunmakta. model endpointi verildiginde baglanip direk konusabiliyorsun. ayrica iframe ile kendi web sayfana entegre edebilirsin.


