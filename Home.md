Client-Request-ID=f6c72c08-53bc-11ec-8df6-5cf9388a50f8 Retry policy did not allow for a retry: Server-Timestamp=Thu, 02 Dec 2021 22:12:40 GMT, Server-Request-ID=8cc654ad-d01e-00b0-66c9-e72f40000000, HTTP status code=409, Exception=The specified container is being deleted. Try operation later.<?xml version="1.0" encoding="utf-8"?><Error><Code>ContainerBeingDeleted</Code><Message>The specified container is being deleted. Try operation later.RequestId:8cc654ad-d01e-00b0-66c9-e72f40000000Time:2021-12-02T22:12:40.4870482Z</Message></Error>.
Client-Request-ID=f6f52ae0-53bc-11ec-8df6-5cf9388a50f8 Retry policy did not allow for a retry: Server-Timestamp=Thu, 02 Dec 2021 22:12:40 GMT, Server-Request-ID=8cc654b5-d01e-00b0-6bc9-e72f40000000, HTTP status code=404, Exception=The specified container does not exist.<?xml version="1.0" encoding="utf-8"?><Error><Code>ContainerNotFound</Code><Message>The specified container does not exist.RequestId:8cc654b5-d01e-00b0-6bc9-e72f40000000Time:2021-12-02T22:12:40.5090357Z</Message></Error>.
Traceback (most recent call last):
  File "test_sas.py", line 19, in <module>
    service.create_blob_from_path(container_name,'sample_blob1',file_path)
  File "/Users/heday1972/opt/anaconda3/lib/python3.8/site-packages/azure/storage/blob/blockblobservice.py", line 398, in create_blob_from_path
    return self.create_blob_from_stream(
  File "/Users/heday1972/opt/anaconda3/lib/python3.8/site-packages/azure/storage/blob/blockblobservice.py", line 520, in create_blob_from_stream
    resp = self._put_blob(
  File "/Users/heday1972/opt/anaconda3/lib/python3.8/site-packages/azure/storage/blob/blockblobservice.py", line 921, in _put_blob
    return self._perform_request(request, _parse_base_properties)
  File "/Users/heday1972/opt/anaconda3/lib/python3.8/site-packages/azure/storage/common/storageclient.py", line 362, in _perform_request
    raise ex
  File "/Users/heday1972/opt/anaconda3/lib/python3.8/site-packages/azure/storage/common/storageclient.py", line 297, in _perform_request
    raise ex
  File "/Users/heday1972/opt/anaconda3/lib/python3.8/site-packages/azure/storage/common/storageclient.py", line 282, in _perform_request
    _http_error_handler(
  File "/Users/heday1972/opt/anaconda3/lib/python3.8/site-packages/azure/storage/common/_error.py", line 118, in _http_error_handler
    raise AzureHttpError(message, http_error.status)
azure.common.AzureMissingResourceHttpError: The specified container does not exist.
<?xml version="1.0" encoding="utf-8"?><Error><Code>ContainerNotFound</Code><Message>The specified container does not exist.
RequestId:8cc654b5-d01e-00b0-6bc9-e72f40000000
Time:2021-12-02T22:12:40.5090357Z</Message></Error>
(base) HedayMac:block_blob_services heday1972$ python test_sas.py 
Traceback (most recent call last):
  File "test_sas.py", line 23, in <module>
    for blob in blobs:
NameError: name 'blobs' is not defined
(base) HedayMac:block_blob_services heday1972$ python test_sas.py 
Client-Request-ID=22e37242-53bd-11ec-8be1-5cf9388a50f8 Retry policy did not allow for a retry: Server-Timestamp=Thu, 02 Dec 2021 22:13:54 GMT, Server-Request-ID=37be0b24-301e-0010-2ec9-e7e026000000, HTTP status code=409, Exception=The specified container already exists.<?xml version="1.0" encoding="utf-8"?><Error><Code>ContainerAlreadyExists</Code><Message>The specified container already exists.RequestId:37be0b24-301e-0010-2ec9-e7e026000000Time:2021-12-02T22:13:54.2836683Z</Message></Error>.
(base) HedayMac:block_blob_services heday1972$ python test_sas.py 
sample_blob1
(base) HedayMac:block_blob_services heday1972$ python test_sas.py 
sample_blob1
(base) HedayMac:block_blob_services heday1972$ python test_sas.py 
sample_blob1
(base) HedayMac:block_blob_services heday1972$ python test_sas.py 
sample_blob1
(base) HedayMac:block_blob_services heday1972$ python test_sas.py 
Client-Request-ID=6abe48f4-5682-11ec-8fe1-5cf9388a50f8 Retry policy did not allow for a retry: Server-Timestamp=Mon, 06 Dec 2021 10:51:07 GMT, Server-Request-ID=3b13b781-b01e-000a-048f-eacf49000000, HTTP status code=403, Exception=Server failed to authenticate the request. Make sure the value of Authorization header is formed correctly including the signature.<?xml version="1.0" encoding="utf-8"?><Error><Code>AuthenticationFailed</Code><Message>Server failed to authenticate the request. Make sure the value of Authorization header is formed correctly including the signature.RequestId:3b13b781-b01e-000a-048f-eacf49000000Time:2021-12-06T10:51:07.9430078Z</Message><AuthenticationErrorDetail>sr is mandatory. Cannot be empty</AuthenticationErrorDetail></Error>.
Traceback (most recent call last):
  File "test_sas.py", line 19, in <module>
    service.create_blob_from_path(container_name,'sample_blob1',file_path)
  File "/Users/heday1972/opt/anaconda3/lib/python3.8/site-packages/azure/storage/blob/blockblobservice.py", line 398, in create_blob_from_path
    return self.create_blob_from_stream(
  File "/Users/heday1972/opt/anaconda3/lib/python3.8/site-packages/azure/storage/blob/blockblobservice.py", line 520, in create_blob_from_stream
    resp = self._put_blob(
  File "/Users/heday1972/opt/anaconda3/lib/python3.8/site-packages/azure/storage/blob/blockblobservice.py", line 921, in _put_blob
    return self._perform_request(request, _parse_base_properties)
  File "/Users/heday1972/opt/anaconda3/lib/python3.8/site-packages/azure/storage/common/storageclient.py", line 362, in _perform_request
    raise ex
  File "/Users/heday1972/opt/anaconda3/lib/python3.8/site-packages/azure/storage/common/storageclient.py", line 297, in _perform_request
    raise ex
  File "/Users/heday1972/opt/anaconda3/lib/python3.8/site-packages/azure/storage/common/storageclient.py", line 282, in _perform_request
    _http_error_handler(
  File "/Users/heday1972/opt/anaconda3/lib/python3.8/site-packages/azure/storage/common/_error.py", line 118, in _http_error_handler
    raise AzureHttpError(message, http_error.status)
azure.common.AzureHttpError: Server failed to authenticate the request. Make sure the value of Authorization header is formed correctly including the signature.
<?xml version="1.0" encoding="utf-8"?><Error><Code>AuthenticationFailed</Code><Message>Server failed to authenticate the request. Make sure the value of Authorization header is formed correctly including the signature.
RequestId:3b13b781-b01e-000a-048f-eacf49000000
Time:2021-12-06T10:51:07.9430078Z</Message><AuthenticationErrorDetail>sr is mandatory. Cannot be empty</AuthenticationErrorDetail></Error>




Client-Request-ID=ba4819da-5683-11ec-b890-5cf9388a50f8 Retry policy did not allow for a retry: Server-Timestamp=Mon, 06 Dec 2021 11:00:30 GMT, Server-Request-ID=f8179bcf-501e-0088-1690-ea6e19000000, HTTP status code=403, Exception=Server failed to authenticate the request. Make sure the value of Authorization header is formed correctly including the signature.<?xml version="1.0" encoding="utf-8"?><Error><Code>AuthenticationFailed</Code><Message>Server failed to authenticate the request. Make sure the value of Authorization header is formed correctly including the signature.RequestId:f8179bcf-501e-0088-1690-ea6e19000000Time:2021-12-06T11:00:31.3939966Z</Message><AuthenticationErrorDetail>sr is mandatory. Cannot be empty</AuthenticationErrorDetail></Error>.
Traceback (most recent call last):
  File "test_sas.py", line 23, in <module>
    blobs = service.list_blobs(container_name)
  File "/Users/heday1972/opt/anaconda3/lib/python3.8/site-packages/azure/storage/blob/baseblobservice.py", line 1216, in list_blobs
    resp = self._list_blobs(*args, **kwargs)
  File "/Users/heday1972/opt/anaconda3/lib/python3.8/site-packages/azure/storage/blob/baseblobservice.py", line 1287, in _list_blobs
    return self._perform_request(request, _convert_xml_to_blob_list, operation_context=_context)
  File "/Users/heday1972/opt/anaconda3/lib/python3.8/site-packages/azure/storage/common/storageclient.py", line 362, in _perform_request
    raise ex
  File "/Users/heday1972/opt/anaconda3/lib/python3.8/site-packages/azure/storage/common/storageclient.py", line 297, in _perform_request
    raise ex
  File "/Users/heday1972/opt/anaconda3/lib/python3.8/site-packages/azure/storage/common/storageclient.py", line 282, in _perform_request
    _http_error_handler(
  File "/Users/heday1972/opt/anaconda3/lib/python3.8/site-packages/azure/storage/common/_error.py", line 118, in _http_error_handler
    raise AzureHttpError(message, http_error.status)
azure.common.AzureHttpError: Server failed to authenticate the request. Make sure the value of Authorization header is formed correctly including the signature.
<?xml version="1.0" encoding="utf-8"?><Error><Code>AuthenticationFailed</Code><Message>Server failed to authenticate the request. Make sure the value of Authorization header is formed correctly including the signature.
RequestId:f8179bcf-501e-0088-1690-ea6e19000000
Time:2021-12-06T11:00:31.3939966Z</Message><AuthenticationErrorDetail>sr is mandatory. Cannot be empty</AuthenticationErrorDetail></Error>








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