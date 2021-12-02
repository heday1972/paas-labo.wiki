problem regarding SAS token query string

<AuthenticationErrorDetail>sr is mandatory. Cannot be empty</AuthenticationErrorDetail></Error>

https://github.com/Azure/azure-storage-python/blob/b8c5c9a1bc73065fd015c0fec75617cef263c6ee/azure-storage-blob/azure/storage/blob/_serialization.py

Python 3.8.8

azure-common==1.1.27
azure-core==1.20.1
azure-nspkg==3.0.2
azure-storage==0.36.0
azure-storage-blob==0.37.1
azure-storage-common==0.37.1
azure-storage-nspkg==3.1.0
oauthlib==3.1.1

https://github.com/Azure/azure-storage-python/issues/609

https://github.com/Azure/azure-storage-python/blob/b8c5c9a1bc73065fd015c0fec75617cef263c6ee/azure-storage-file/azure/storage/file/fileservice.py#L233

https://github.com/Azure/azure-storage-python/blob/b8c5c9a1bc73065fd015c0fec75617cef263c6ee/azure-storage-blob/azure/storage/blob/blockblobservice.py


https://github.com/Azure/azure-storage-python/blob/master/azure-storage-blob/azure/storage/blob/sharedaccesssignature.py

https://github.com/Azure/azure-storage-python/blob/b8c5c9a1bc73065fd015c0fec75617cef263c6ee/azure-storage-blob/azure/storage/blob/blockblobservice.py

https://github.com/Azure/azure-storage-python/blob/master/azure-storage-blob/azure/storage/blob/_serialization.py