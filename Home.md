## url error with python3:

#### Raise error: ssl.SSLError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed (_ssl.c:847)

Failures occurred when tried to load pretrained ResNet50 by python3.6:

> `import torchvision.models as models`

> `model = models.ResNet50(pretrained=True)`

#### the solution is to add two-line codes as follows：

> `import torchvision.models as models`
>   
> `import ssl`
>   
> `ssl._create_default_https_context = ssl._create_unverified_context`
>  
> `model = models.ResNet50(pretrained=True)`