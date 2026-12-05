![[Pasted image 20260923121355.png]]

Gray failiure
ALB cross zone available durumda. 
hata inject edilecek
https://catalog.workshops.aws/event/dashboard/en-US/workshop/lab-1

 three things must be true for either availability or latency impact:
1. The impact must be sustained and cross a threshold, like availability drops below 99.9% or p99 latency rises above 200ms for 3 datapoints in 5 minutes. We don't want a single error or single high latency request to make the AZ appear to be unhealthy.
2. More than one instance is experiencing the impact, we don't want a single bad host to make the whole AZ appear impaired.
3. The quantity of errors or high latency responses make this AZ an outlier compared to the other AZs.

### Words
* mitigate / hafifletmek
* propagated /cogaltilmis
* shallow /sığ (sığ bir kase / shallow bowl)
* 
	
### Okuma
* Latency cloudwatch measurement https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Statistics-definitions.html
* https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Synthetics_Canaries.html (early detection system like canary in a coal mine)
* https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-cloudwatch-metrics.html. (Elastic Load Balancing publishes data points to Amazon CloudWatch for your load balancers)
* https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Create_Composite_Alarm.html
	* Finding Outliers
		* https://en.wikipedia.org/wiki/Chi-squared_test
		* https://en.wikipedia.org/wiki/Standard_score
		* https://en.wikipedia.org/wiki/Median_absolute_deviation
		* https://en.wikipedia.org/wiki/Interquartile_range
		* we're using a static value of 70%, meaning an AZ must account for 70% of the errors or high latency requests to be considered an outlier, which also works very reliably.
	
### Learn
* CloudWatch gibi monitoring araclarindan web arayuzunda meydana gelen aksaklıkların anlayabilmem gerekiyor. Bu nedenle de monitoring araclarinin verdigi mesajları okuyabilmeliyim. 
* Ornegin inavitas'in monitoring adresi nedir?
* canaries uygulamasi nasil calisir. The event is scheduled to run every minute. It issues 60 HTTP requests to the url indicated in the event. The rest of the data tells the function how to record its metrics, like which AZ it is testing, what operation is being tested, and what metric namespace the metrics should be produced in.
* cross zone loadbalancing nedir. sakıncaları nedir , nasil kapatılır. Aksinin maliyeti nedir. 
* Aws FIS nedir ? 
* AWS Systems manager ile bir boto kodu mesela FIS servisini calistiracak sekilde ayarlanabiliyor. 

### Code


```
import json

import http.client

import urllib.parse

import urllib

import time

import functools

import copy

import os

import traceback

import uuid

import requests

from inspect import getfullargspec

from dateutil import parser

from datetime import datetime, timedelta, timezone

from aws_embedded_metrics import metric_scope

from aws_xray_sdk.core import xray_recorder

from aws_xray_sdk.core import patch_all

from requests.packages.urllib3.util.retry import Retry

from requests.adapters import HTTPAdapter

  

ignore_ssl_errors = os.environ.get("IGNORE_SSL_ERRORS")

region = os.environ.get("REGION")

#session = requests.Session()

#session.mount("http://", HTTPAdapter(max_retries = 0))

  

try:

timeout = float(os.environ.get("TIMEOUT"))

except (TypeError, ValueError):

timeout = 2.0

  

#patch_all(double_patch=True)

patch_all()

  

def parameterized(dec):

def layer(*args, **kwargs):

def repl(f):

return dec(f, *args, **kwargs)

return repl

return layer

  

@parameterized

def latency_timer(method, metric_parameter_name):

"""Measure method latency"""

argspec = getfullargspec(method)

argument_index = argspec.args.index(metric_parameter_name)

  

@functools.wraps(method)

def timed(*args, **kwargs):

start = time.perf_counter()

code = method(*args, **kwargs)

end = time.perf_counter()

  

metrics = None

if metric_parameter_name in kwargs:

metrics = kwargs.get(metric_parameter_name, None)

elif argument_index > -1:

metrics = args[argument_index]

if metrics is not None:

if code is not None and code >= 200 and code <= 399:

metrics.put_metric("SuccessLatency", (end - start) * 1000, "Milliseconds")

else:

metrics.put_metric("FaultLatency", (end - start) * 1000, "Milliseconds")

else:

print("Metrics parameter not found.")

return code

return timed

  

@metric_scope

@latency_timer("metrics")

@xray_recorder.capture('url_check')

def verify_request(context, item, method, id, metrics = None):

method_start = (time.time() * 1000)

metrics.set_property("MethodStartTime", round(method_start))

code = None

if "postData" in item:

post_data = item["postData"]

else:

post_data = ""

  

if "headers" in item:

headers = item["headers"]

else:

headers = {}

  

url = item["url"]

operation = item["operation"]

fault_boundary_id = item["faultBoundaryId"]

fault_boundary = item["faultBoundary"]

metric_namespace = item["metricNamespace"]

  

xray_recorder.put_annotation("Source", "canary")

xray_recorder.put_annotation("Url", url)

xray_recorder.put_annotation("Operation", operation)

  

try:

metrics.context.properties.clear()

metrics.set_namespace(metric_namespace)

  

metrics.set_property("Method", method)

metrics.set_property("Url", url)

metrics.set_property("PostData", post_data)

parsed_url = urllib.parse.urlparse(url)

user_agent = "lambda-canary-python3.13"

h = copy.deepcopy(headers)

if "User-Agent" in h:

h["User-Agent"] = " ".join([user_agent, h["User-Agent"]])

else:

h["User-Agent"] = "{}".format(user_agent)

metrics.set_property("LambdaRequestId", id)

h["X-Lambda-RequestId"] = id

invocation_id = str(uuid.uuid4())

metrics.set_property("InvocationId", invocation_id)

h["X-Invocation-Id"] = invocation_id

metrics.set_property("Headers", h)

if fault_boundary == "az":

metrics.set_dimensions({"Operation": operation, "AZ-ID": fault_boundary_id, "Region": region })

else:

metrics.set_dimensions({"Operation": operation, "Region": fault_boundary_id })

verify = not (parsed_url.scheme == "https" and ignore_ssl_errors == True)

error = False

  

try:

start = (time.time() * 1000)

metrics.set_property("RequestStartTime", round(start))

response = requests.request(method = method, headers = h, url = url, data = str(post_data), verify = verify, timeout = timeout, stream = True)

data = response.text

response_end = time.time() * 1000

if response.raw._connection and response.raw._connection.sock:

sock = response.raw._connection.sock.getsockname()

metrics.set_property("RemoteIpAddress", str(sock[0]) + ":" + str(sock[1]))

else:

metrics.set_property("RemoteIpAddress", "Unknown")

metrics.set_property("ResponseReceivedTime", round(response_end))

metrics.put_metric("TimeToResponseReceived", response_end - start, "Milliseconds")

except http.client.RemoteDisconnected as e:

metrics.set_property("RemoteDisconnected", str(e))

error = True

except http.client.HTTPException as e:

metrics.set_property("HTTPException", str(e))

error = True

except ConnectionError as e: # networking problem, DNS failure, refused connection

metrics.set_property("ConnectionError", str(e))

error = True

except TimeoutError as e:

metrics.set_property("TimeoutError", str(e))

error = True

except Exception as e:

metrics.set_property("GenericError", str(e))

metrics.set_property("Traceback", traceback.format_exc())

error = True

if error == True:

metrics.put_metric("Failure", 1, "Count")

metrics.put_metric("Fault", 0, "Count")

metrics.put_metric("Error", 0, "Count")

metrics.put_metric("Success", 0, "Count")

return None

code = response.status_code

response_headers = dict(response.headers)

  

metrics.set_property("HttpStatusCode", code)

metrics.set_property("ResponseHeaders", response_headers)

if response.reason:

metrics.set_property("Reason", response.reason)

try:

data = response.text

json_obj = json.loads(data)

metrics.set_property("Response", json_obj)

response_decode_end = time.time() * 1000

metrics.set_property("ResponseDecodedTime", round(response_decode_end))

metrics.put_metric("TimeToResponseBodyRead", response_decode_end - start, "Milliseconds")

except Exception as e:

metrics.set_property("ResponseDecodeError", str(e))

  

metrics.put_metric("Success", (1 if code >= 200 and code <= 399 else 0), "Count")

metrics.put_metric("Error", (1 if code >= 400 and code <= 499 else 0), "Count")

metrics.put_metric("Fault", (1 if code >= 500 and code <= 599 else 0), "Count")

metrics.put_metric("Failure", 0, "Count")

  

method_end = (time.time() * 1000)

metrics.set_property("MethodStartTime", round(method_end))

metrics.set_property("MethodInvocationTime", method_end - method_start)

return code

  

except Exception as e:

metrics.set_property("GenericError", str(e))

metrics.set_property("Traceback", traceback.format_exc())

if code is None:

metrics.put_metric("Success", 0, "Count")

metrics.put_metric("Error", 0, "Count")

metrics.put_metric("Fault", 0, "Count")

metrics.put_metric("Failure", 1, "Count")

else:

metrics.put_metric("Success", (1 if code >= 200 and code <= 399 else 0), "Count")

metrics.put_metric("Error", (1 if code >= 400 and code <= 499 else 0), "Count")

metrics.put_metric("Fault", (1 if code >= 500 and code <= 599 else 0), "Count")

metrics.put_metric("Failure", 0, "Count")

  

@metric_scope

@xray_recorder.capture('handler')

def handler(event, context, metrics):

start = time.perf_counter()

metrics.set_namespace("Canaries")

metrics.set_dimensions({"FunctionName": context.function_name, "Region": os.environ.get("AWS_REGION") })

metrics.set_property("CanaryName", context.function_name)

metrics.set_property("Event", event)

if context.aws_request_id:

metrics.set_property("AWSRequestIdPresent", True)

metrics.set_property("LambdaRequestId", context.aws_request_id)

id = context.aws_request_id

else:

metrics.set_property("AWSRequestIdPresent", False)

id = str(uuid.uuid4())

metrics.set_property("LambdaRequestId", id)

  

xray_recorder.put_annotation("Source", "canary")

  

errors = []

tracebacks = []

  

if "parameters" in event and event["parameters"] is not None:

request_count = 10

if "requestCount" in event["parameters"] and event["parameters"]["requestCount"] is not None:

request_count = int(event["parameters"]["requestCount"])

  

methods = event["parameters"]["methods"]

  

if methods is None or len(methods) == 0:

methods = [ "GET" ]

  

for method in methods:

for x in range(0, request_count):

try:

verify_request(context, event["parameters"], method, id)

time.sleep(1)

except Exception as e:

errors.append(str(e))

tracebacks.append(traceback.format_exc())

metrics.set_property("Errors", errors)

metrics.set_property("Tracebacks", tracebacks)

end = time.perf_counter()

metrics.put_metric("TotalProcessingLatency", (end - start) * 1000, "Milliseconds")

  

return None
```

If the alarms, metrics, and dashboards feel a little complicated to setup and build yourself, that's because they can be. There is a lot of available information to think through and combine to provide signals about single-AZ impact. To simplify the setup and use reasonable defaults, this workshop uses an open-source CDK construct (available in TypeScript, Go, Python, Java, and .NET) to simplify setting up the necessary observability. To use the CDK construct, you define your service like this:

```
var wildRydesService = new Service(new ServiceProps(){
    ServiceName = "WildRydes",
    BaseUrl = "http://www.example.com",
    FaultCountThreshold = 25,
    AvailabilityZoneNames = vpc.AvailabilityZones,
    Period = Duration.Seconds(60),
    LoadBalancer = loadBalancer,
    TargetGroups = [ ec2TargetGroup, eksTargetGroup ],
    DefaultAvailabilityMetricDetails = new ServiceMetricDetails(new ServiceMetricDetailsProps() {
        AlarmStatistic = "Sum",
        DatapointsToAlarm = 3,
        EvaluationPeriods = 5,
        FaultAlarmThreshold = 1,
        FaultMetricNames = new string[] { "Fault" },
        GraphedFaultStatistics = new string[] { "Sum" },
        GraphedSuccessStatistics = new string[] { "Sum" },
        MetricNamespace = metricsNamespace,
        Period = Duration.Seconds(60),
        SuccessAlarmThreshold = 99,
        SuccessMetricNames = new string[] {"Success"},
        Unit = Unit.COUNT,
    }),
    DefaultLatencyMetricDetails = new ServiceMetricDetails(new ServiceMetricDetailsProps(){
        AlarmStatistic = "p99",
        DatapointsToAlarm = 3,
        EvaluationPeriods = 5,
        FaultAlarmThreshold = 1,
        FaultMetricNames = new string[] { "FaultLatency" },
        GraphedFaultStatistics = new string[] { "p50" },
        GraphedSuccessStatistics = new string[] { "p50", "p99", "tm50", "tm99" },
        MetricNamespace = metricsNamespace,
        Period = Duration.Seconds(60),
        SuccessAlarmThreshold = 100,
        SuccessMetricNames = new string[] {"SuccessLatency"},
        Unit = Unit.MILLISECONDS,
    }),
    DefaultContributorInsightRuleDetails =  new ContributorInsightRuleDetails(new ContributorInsightRuleDetailsProps() {
        AvailabilityZoneIdJsonPath = azIdJsonPath,
        FaultMetricJsonPath = faultMetricJsonPath,
        InstanceIdJsonPath = instanceIdJsonPath,
        LogGroups = serverLogGroups,
        OperationNameJsonPath = operationNameJsonPath,
        SuccessLatencyMetricJsonPath = successLatencyMetricJsonPath
    }),
    CanaryTestProps = new AddCanaryTestProps() {
        RequestCount = 10,
        LoadBalancer = loadBalancer,
        Schedule = "rate(1 minute)",
        NetworkConfiguration = new NetworkConfigurationProps() {
            Vpc = vpc,
            SubnetSelection = new SubnetSelection() { SubnetType = SubnetType.PRIVATE_ISOLATED }
        }
    }
});
wildRydesService.AddOperation(new Operation(new OperationProps() {
    OperationName = "Signin",
    Path = "/signin",
    Service = wildRydesService,
    Critical = true,
    HttpMethods = new string[] { "GET" },
    ServerSideAvailabilityMetricDetails = new OperationMetricDetails(new OperationMetricDetailsProps() {
        OperationName = "Signin",
        MetricDimensions = new MetricDimensions(new Dictionary<string, string> {{ "Operation", "Signin"}}, "AZ-ID", "Region")
    }, wildRydesService.DefaultAvailabilityMetricDetails),
    ServerSideLatencyMetricDetails = new OperationMetricDetails(new OperationMetricDetailsProps() {
        OperationName = "Signin",
        SuccessAlarmThreshold = 150,
        MetricDimensions = new MetricDimensions(new Dictionary<string, string> {{ "Operation", "Signin"}}, "AZ-ID", "Region")
    }, wildRydesService.DefaultLatencyMetricDetails),
    CanaryTestLatencyMetricsOverride = new CanaryTestMetricsOverride(new CanaryTestMetricsOverrideProps() {
        SuccessAlarmThreshold = 250
    })
}));
wildRydesService.AddOperation(new Operation(new OperationProps() {
    OperationName = "Pay",
    Path = "/pay",
    Service = wildRydesService,
    HttpMethods = new string[] { "GET" },
    Critical = true,
    ServerSideAvailabilityMetricDetails = new OperationMetricDetails(new OperationMetricDetailsProps() {
        OperationName = "Pay",
        MetricDimensions = new MetricDimensions(new Dictionary<string, string> {{ "Operation", "Pay"}}, "AZ-ID", "Region")
    }, wildRydesService.DefaultAvailabilityMetricDetails),
    ServerSideLatencyMetricDetails = new OperationMetricDetails(new OperationMetricDetailsProps() {
        OperationName = "Pay",
        SuccessAlarmThreshold = 200,
        MetricDimensions = new MetricDimensions(new Dictionary<string, string> {{ "Operation", "Pay"}}, "AZ-ID", "Region")
    }, wildRydesService.DefaultLatencyMetricDetails),
    CanaryTestLatencyMetricsOverride = new CanaryTestMetricsOverride(new CanaryTestMetricsOverrideProps() {
        SuccessAlarmThreshold = 300
    })
}));
wildRydesService.AddOperation(new Operation(new OperationProps() {
    OperationName = "Ride",
    Path = "/ride",
    Service = wildRydesService,
    HttpMethods = new string[] { "GET" },
    Critical = true,
    ServerSideAvailabilityMetricDetails = new OperationMetricDetails(new OperationMetricDetailsProps() {
        OperationName = "Ride",
        MetricDimensions = new MetricDimensions(new Dictionary<string, string> {{ "Operation", "Ride"}}, "AZ-ID", "Region")
    }, wildRydesService.DefaultAvailabilityMetricDetails),
    ServerSideLatencyMetricDetails = new OperationMetricDetails(new OperationMetricDetailsProps() {
        OperationName = "Ride",
        SuccessAlarmThreshold = 350,
        MetricDimensions = new MetricDimensions(new Dictionary<string, string> {{ "Operation", "Ride"}}, "AZ-ID", "Region")
    }, wildRydesService.DefaultLatencyMetricDetails),
    CanaryTestLatencyMetricsOverride = new CanaryTestMetricsOverride(new CanaryTestMetricsOverrideProps() {
        SuccessAlarmThreshold = 550
    })
}));
wildRydesService.AddOperation(new Operation(new OperationProps() {
    OperationName = "Home",
    Path = "/home",
    Service = wildRydesService,
    HttpMethods = new string[] { "GET" },
    Critical = true,
    ServerSideAvailabilityMetricDetails = new OperationMetricDetails(new OperationMetricDetailsProps() {
        OperationName = "Home",
        MetricDimensions = new MetricDimensions(new Dictionary<string, string> {{ "Operation", "Ride"}}, "AZ-ID", "Region")
    }, wildRydesService.DefaultAvailabilityMetricDetails),
    ServerSideLatencyMetricDetails = new OperationMetricDetails(new OperationMetricDetailsProps() {
        OperationName = "Home",
        SuccessAlarmThreshold = 100,
        MetricDimensions = new MetricDimensions(new Dictionary<string, string> {{ "Operation", "Ride"}}, "AZ-ID", "Region")
    }, wildRydesService.DefaultLatencyMetricDetails),
    CanaryTestLatencyMetricsOverride = new CanaryTestMetricsOverride(new CanaryTestMetricsOverrideProps() {
        SuccessAlarmThreshold = 200
    })
}));
```

Then you provide that service definition to the CDK construct.

```
InstrumentedServiceMultiAZObservability multiAvailabilityZoneObservability = new InstrumentedServiceMultiAZObservability(this, "MultiAZObservability", new InstrumentedServiceMultiAZObservabilityProps() {
    Service = wildRydesService,
    CreateDashboards = true,
    Interval = Duration.Minutes(60), // The interval for the dashboard
    OutlierDetectionAlgorithm = OutlierDetectionAlgorithm.STATIC
});
```

This creates the metrics, alarms, canary functions, and dashboards used in this workshop. You define the characteristics of the service, default values for metrics and alarms, and then add operations as well as any overrides for default values that you need. The construct can also automatically create synthetic canaries that test each operation with a very simple HTTP check, or you can configure your own synthetics and just tell the construct about the metric details and optionally log files.

If you don't have service specific logs and custom metrics with per-AZ dimensions, you can still use the construct to evaluate ALB and/or NAT Gateway metrics to find single AZ impairments.

```
BasicServiceMultiAZObservability multiAvailabilityZoneObservability = new BasicServiceMultiAZObservability(this, "MultiAZObservability", new BasicServiceMultiAZObservabilityProps() {
    ApplicationLoadBalancerProps = new ApplicationLoadBalancerDetectionProps() {
        AlbTargetGroupMap = [
            new AlbTargetGroupMap() {
                ApplicationLoadBalancer = this.LoadBalancer,
                TargetGroups = [
                    targetGroup1,
                    targetGroup2
                ]
            }
        ],
        LatencyStatistic = Stats.Percentile(99),
        FaultCountPercentThreshold = 1,
        LatencyThreshold = Duration.Millis(500)
    },
    NatGatewayProps = new NatGatewayDetectionProps() {
        natGateways = new Dictionary<string, CfnNatGateway>() {
            {"us-east-2a", natGateway1},
            {"us-east-2b", natGateway2},
            {"us-east-2c", natGateway3}
        },
        packetLossPercentThreshold: 0.01
    },
    CreateDashboard = true,
    DatapointsToAlarm = 2,
    EvaluationPeriods = 3,
    ServiceName = "WildRydes",
    Period = Duration.Seconds(60),
    Interval = Duration.Minutes(60),          
});
```

https://github.com/cdklabs/cdk-multi-az-observability

https://docs.aws.amazon.com/whitepapers/latest/advanced-multi-az-resilience-patterns/availability-zone-independence.html
cross zone load balancing

https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/how-elastic-load-balancing-works.html

Our canaries, and hence our customers, are having a different experience than the server-side metrics are indicating. We can see that from the canary's perspective that there's regional impact; it appears that all three AZs are impacted. The way the canary is making this determination is by testing the DNS A record ELB provides for our ALB, e.g. `name-id.elb.us-east-2.amazonaws.com` as well as the [zonal DNS names](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html#dns-name)  like `us-east-2a.name-id.elb.us-east-2.amazonaws.com`. So, in total, the canary is testing 4 endpoints for this application:

- `https://name-id.elb.us-east-2.amazonaws.com/ride`
- `https://us-east-2a.name-id.elb.us-east-2.amazonaws.com/ride`
- `https://us-east-2b.name-id.elb.us-east-2.amazonaws.com/ride`
- `https://us-east-2c.name-id.elb.us-east-2.amazonaws.com/ride`

For each of these endpoints, the canary is observing a spike in p99 latency, so although we've introduced the failure in a single AZ, it's being propagated to every AZ. So even if a customer's request lands on an ALB node in `us-east-2b`, it can still be routed to instances in `us-east-2a` where the impact is occuring.


