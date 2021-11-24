Experiment with formatting won't benefit from some of our doc tooling capabilities.

# Contents
1. [Misc formats](#Misc-formats)
1. [Linked text](#Linked-text)
1. [Table formats](#Table-formats)
1. [Fenced code block](#Fenced-code-block)
1. [Image](#image)

# H1 title
## H2 title
### H3 title
#### H4 title
##### H5 title -- diminishing returns

Do I want to configure a GitHub Pages theme?


***

## Misc formats

**Bold** text

_Italic_ text

## Linked text
[VPC API](https://cloud.ibm.com/apidocs/vpc)

[john.doe@example.com](mailto:john.doe@example.com)

## Table formats

| Region name             | Region   | Endpoint (service URL)                   |
|-------------------------|----------|------------------------------------------|
| US South                | us-south | `https://us-south.iaas.cloud.ibm.com/v1` |
| US East                 | us-east  | `https://us-east.iaas.cloud.ibm.com/v1`  |
| Toronto                 | ca-tor   | `https://ca-tor.iaas.cloud.ibm.com/v1`   |
| United Kingdom          | eu-gb    | `https://eu-gb.iaas.cloud.ibm.com/v1`    |
| EU - Germany            | eu-de    | `https://eu-de.iaas.cloud.ibm.com/v1`    |
| Tokyo                   | jp-tok   | `https://jp-tok.iaas.cloud.ibm.com/v1`   |
| Osaka                   | jp-osa   | `https://jp-osa.iaas.cloud.ibm.com/v1`   |
| Sydney                  | au-syd   | `https://au-syd.iaas.cloud.ibm.com/v1`   |
| São Paulo               | br-sao   | `https://br-sao.iaas.cloud.ibm.com/v1`   |

## Fenced code block 

Seems to support languages)

```java
Authenticator authenticator = new IamAuthenticator("{apikey}");
Vpc service = new Vpc("{version}", Vpc.DEFAULT_SERVICE_NAME, authenticator);
setServiceUrl("https://eu-gb.iaas.cloud.ibm.com/v1");
```

```go
 authenticator := &core.IamAuthenticator{
    ApiKey: "{apikey}",
  }

  options := &vpcv1.VpcV1Options{
    Authenticator: authenticator,
    URL:  "https://eu-gb.iaas.cloud.ibm.com/v1",
  }
```

```node
const service = {
  authenticator: new IamAuthenticator({
    apikey: '{apikey}'
  }),
  serviceUrl: 'https://eu-gb.iaas.cloud.ibm.com/v1'
};
const vpcService = new VpcV1(service);
```

```python
from ibm_vpc import VpcV1
from ibm_cloud_sdk_core.authenticators import IAMAuthenticator

authenticator = IAMAuthenticator('apikey')
service = VpcV1(authenticator=authenticator)
service.set_service_url('https://eu-gb.iaas.cloud.ibm.com/v1')
```

## Image
![A saucy lamb](https://github.com/kparr/wiki-pub/blob/main/do-what-i-want.png)
