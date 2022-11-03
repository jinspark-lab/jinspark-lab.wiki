
## Log Shipping

### Options

1. CloudWatch Logs (AwsLogDriver)

- Pros
 : Easy to implement.      
 : Built-In Log monitoring & Analytics System (CloudWatch Logs).     

- Cons
 : By default, it collects every STDOUT logs.     
 : It is expensive solution.    

> Use it to analyze hot-path logs.    

2. Kinesis Data FireHose

- Pros
 : Can store logs in various destinations.      
 : Cost Optimized options for log shipping & buffering.      

- Cons
 : To integrate it with App Server, We cannot implement Natively via CDK (need to put Delivery Stream manually) 
 : In CDK, Kinesis Data Firehose does not support OpenSearch Destination natively (Only S3 Bucket native support)     
 : If we want to use it, we should use Kinesis Agent / Kinesis SDK.      

> Use it to analyze general logs. Implement it with SDK, rather than using Kinesis Agent (Want to control via Code)        

3. FluentD / FluentBit (FireLens)

- Pros
 : Can seperate Log shipping codes from Application Codes easily        
 : Most general way to implement log shipping in Container environment           
 : Can use FireLens for Log Router         

- Cons
 : Native support from Containers -> FireLens(FluentD/FluentBit), but it is not supported after. We need to configure it inside FluentD/Fluentbit Configuration         
 : No native support for Kinesis Data Firehose, and difficult to integrate with CDK, since those are 3rd party libraries.          

> Need to research more

## Log Storage

## Log Analysis


