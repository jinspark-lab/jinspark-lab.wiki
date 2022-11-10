
# Log Shipping

## In terms of interface

### Direct PUT

- Pros       
(1) Easy to implement

- Cons        
(1) Not the best option for backend resiliency

### PUT via queue / buffer

- Pros       
(1) Reasonable performance & excellent resiliency            
(2) Able to implement via CDK

- Cons             
(1) Considering to use Kafka, some issues to tackle on CDK side 

### API way        

- Pros           
(1) Easy to access from each services         
(2) Easy to design as Infrastructure as a code       

- Cons          
(1) More hops to consider          
(2) May incur additional latencies depends on its design      

## In terms of shipping options

### CloudWatch Logs (AwsLogDriver)

- Pros.        
 : Easy to implement and put logs directly.      
 : Built-In Log monitoring & Analytics System (CloudWatch Logs).     

- Cons.      
 : By default, it collects every STDOUT logs.     
 : It is expensive solution.    

> Use it to analyze hot-path logs.    

### Kinesis Data FireHose

- Pros.       
 : Can store logs in various destinations.      
 : Cost Optimized options for log shipping & buffering.      

- Cons.        
 : To integrate it with App Server, We cannot implement Natively via CDK (need to put Delivery Stream manually)       
 : If we want to use it, we should use Kinesis Agent / Kinesis SDK.      

> Use it to analyze general logs. Implement it with SDK, rather than using Kinesis Agent (Want to control via Code)        

*! Issues using Kinesis Data Firehose.       
 : Using Kinesis Firehose SDK, Data record should be base64 encoded string. It is directly forwarded to Elasticsearch and makes an error (expected JSON, but received String).        
 : Can solve converting issue using Lambda function, but L1 CDK construct does not support Lambda Integration.       


### FluentD / FluentBit (FireLens)

- Pros        
 : Can seperate Log shipping codes from Application Codes easily        
 : Most general way to implement log shipping in Container environment           
 : Can use FireLens for Log Router         

- Cons            
 : Native support from Containers -> FireLens(FluentD/FluentBit), but it is not supported after. We need to configure it inside FluentD/Fluentbit Configuration         
 : No native support for Kinesis Data Firehose, and difficult to integrate with CDK, since those are 3rd party libraries.          

> Need to research more

### Kafka / MSK

- Pros.     
 : Performant and versatile

- Cons.     
 : Expensive considering Producers & Consumers infrastructure, and provisioned cost of kafka

> MSK Serverless can be a good option. Set aside the option and check it after
(https://github.com/aws/aws-cdk/issues/20362)

# Log Destination

## Elasticsearch
 : ElasticSearch would be the best option



