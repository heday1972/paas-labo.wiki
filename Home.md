problem regarding SAS token query string

https://stackoverflow.com/questions/59203658/sas-to-access-blob-container-azure-python
pip uninstall azure-storage
pip install azure-storage-blob==2.1.0

which is different from the v2.1 version.

v12 - https://docs.microsoft.com/en-us/azure/storage/blobs/storage-quickstart-blobs-python

v2.1 - https://docs.microsoft.com/en-us/azure/storage/blobs/storage-quickstart-blobs-python-legacy

https://www.titanwolf.org/Network/q/81b266a2-b6b1-448b-bf0d-cd5431282e88/y
https://github.com/Azure/azure-storage-python/issues/462
https://github.com/Azure/azure-storage-python/issues/543

https://github.com/Azure/azure-storage-python/blob/b8c5c9a1bc73065fd015c0fec75617cef263c6ee/azure-storage-blob/azure/storage/blob/baseblobservice.py

baseblobservice.py

if self.account_key:
            self.authentication = _StorageSharedKeyAuthentication(
                self.account_name,
                self.account_key,
                self.is_emulated
            )
        elif self.sas_token:
            self.authentication = _StorageSASAuthentication(self.sas_token)
        elif self.token_credential:
            self.authentication = self.token_credential
        else:
            self.authentication = _StorageNoAuthentication()



Fixed the handling of path style host for emulator
https://github.com/Azure/azure-storage-python/commit/95fca819e5591b77aab7561e385b4a41aa23741d#diff-4703f9195e2d7fbdb58a7d7d802061b9206f6b43376b4c5d312eb5b8185015bb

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



https://docs.microsoft.com/ja-jp/rest/api/datalakeanalytics/storage-accounts/list-sas-tokens



https://github.com/Azure/azure-storage-python/issues/609

https://github.com/Azure/azure-storage-python/blob/b8c5c9a1bc73065fd015c0fec75617cef263c6ee/azure-storage-file/azure/storage/file/fileservice.py#L233

https://github.com/Azure/azure-storage-python/blob/b8c5c9a1bc73065fd015c0fec75617cef263c6ee/azure-storage-blob/azure/storage/blob/blockblobservice.py


https://github.com/Azure/azure-storage-python/blob/master/azure-storage-blob/azure/storage/blob/sharedaccesssignature.py

https://github.com/Azure/azure-storage-python/blob/b8c5c9a1bc73065fd015c0fec75617cef263c6ee/azure-storage-blob/azure/storage/blob/blockblobservice.py

https://github.com/Azure/azure-storage-python/blob/master/azure-storage-blob/azure/storage/blob/_serialization.py