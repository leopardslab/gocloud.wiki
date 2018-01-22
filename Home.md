# gocloud
Cloud services library


gocloud is a golang library which hides differences between different cloud providers(AWS,GCP,Openstack etc) APIs and allows you to manage different cloud resources through a unified and easy to use API.

# Service Types

**Compute**  --allows you to manage cloud and virtual servers.

**Compute Storage**  --allows you to manage Compute storage.

**Container**  --allows users to install and deploy containers onto container based virtualization platforms.

**Load balancer**  --allows you to manager Load Balancer service.

**DNS**  --allows you to manage DNS service.


## Service Providers
### AWS

- EC2 (Compute)
- EC2 Storage
- Amazon Elastic Container Service (Container)
- Elastic Load Balancing
- AWS Route5S

### Google

- Google Compute
- Google Compute  Storage
- Google  Container Service (Container)
- Google Elastic Load Balancing 
- Google DNS 

## Architecture Diagram
![](https://storage.googleapis.com/codein-prod.appspot.com/gci-2017/core_taskupdate/doc/5199650271264768_1516007423_Screen_Shot_1939-10-25_at_1.00.06_PM.png?Expires=1516713138&GoogleAccessId=codein-prod%40appspot.gserviceaccount.com&Signature=gElyskxWBWfsYXbmYHNPU7YtoIDZjsGgQELfQDAQSm3llHxq4k0lNbqUjBc7N54rxqpOTuoiChs%2F547hswbVIdlGxcPd5UnkHINZFlOTBHn9Ane19DqdzQrK8q5B9vi9Ta6XY9nKeqJ8Sz9hwlBRXZ8RUmFD7J7eaaiQLDyK5XWlsNJJscpV7GgKCqLpwkh2LHDwk2KxqaRv1Z8%2FtFdetOINUBTfQF%2B8iYQUcXlufYRG2pICgUtRWhVS1aHXP8IJPCvDs4qPWMlQF%2B%2BDhbuSK3K0xYhCeCr8T0qW2e3Zp4dZ%2F9cGx79BrQ1JKUB4gyvh%2BAnqq554iKJQr1uHeX%2FkEA%3D%3D)