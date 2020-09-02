Error raised from:

> `trainloader = torch.utils.data.DataLoader(trainset, batch_size=BATCH_SIZE, shuffle=True,num_workers=2)`

Env: miniconda3 for python 3.6, Linux version 4.18.0-20-generic 

Solution：

> `num_workers=0`
