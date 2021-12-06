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


(base) HedayMac:block_blob_services heday1972$ python test_sas.py 
sample_blob1
(base) HedayMac:block_blob_services heday1972$ python test_sas.py 
Client-Request-ID=66a4e576-53bb-11ec-b665-5cf9388a50f8 Retry policy did not allow for a retry: Server-Timestamp=Thu, 02 Dec 2021 22:01:28 GMT, Server-Request-ID=c369addb-a01e-009d-1ac8-e7ac80000000, HTTP status code=409, Exception=The specified container is being deleted. Try operation later.<?xml version="1.0" encoding="utf-8"?><Error><Code>ContainerBeingDeleted</Code><Message>The specified container is being deleted. Try operation later.RequestId:c369addb-a01e-009d-1ac8-e7ac80000000Time:2021-12-02T22:01:29.4350749Z</Message></Error>.
Client-Request-ID=66fce8ca-53bb-11ec-b665-5cf9388a50f8 Retry policy did not allow for a retry: Server-Timestamp=Thu, 02 Dec 2021 22:01:28 GMT, Server-Request-ID=c369ade8-a01e-009d-24c8-e7ac80000000, HTTP status code=404, Exception=The specified container does not exist.<?xml version="1.0" encoding="utf-8"?><Error><Code>ContainerNotFound</Code><Message>The specified container does not exist.RequestId:c369ade8-a01e-009d-24c8-e7ac80000000Time:2021-12-02T22:01:29.4570626Z</Message></Error>.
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
RequestId:c369ade8-a01e-009d-24c8-e7ac80000000
Time:2021-12-02T22:01:29.4570626Z</Message></Error>
(base) HedayMac:block_blob_services heday1972$ python test_sas.py 
Client-Request-ID=b5e7e232-53bb-11ec-b398-5cf9388a50f8 Retry policy did not allow for a retry: Server-Timestamp=Thu, 02 Dec 2021 22:03:41 GMT, Server-Request-ID=09fef80e-e01e-0019-7dc8-e7faa8000000, HTTP status code=403, Exception=Server failed to authenticate the request. Make sure the value of Authorization header is formed correctly including the signature.<?xml version="1.0" encoding="utf-8"?><Error><Code>AuthenticationFailed</Code><Message>Server failed to authenticate the request. Make sure the value of Authorization header is formed correctly including the signature.RequestId:09fef80e-e01e-0019-7dc8-e7faa8000000Time:2021-12-02T22:03:42.3508142Z</Message><AuthenticationErrorDetail>sr is mandatory. Cannot be empty</AuthenticationErrorDetail></Error>.
Traceback (most recent call last):
  File "test_sas.py", line 18, in <module>
    service.create_container(container_name)
  File "/Users/heday1972/opt/anaconda3/lib/python3.8/site-packages/azure/storage/blob/baseblobservice.py", line 602, in create_container
    _dont_fail_on_exist(ex)
  File "/Users/heday1972/opt/anaconda3/lib/python3.8/site-packages/azure/storage/common/_error.py", line 101, in _dont_fail_on_exist
    raise error
  File "/Users/heday1972/opt/anaconda3/lib/python3.8/site-packages/azure/storage/blob/baseblobservice.py", line 599, in create_container
    self._perform_request(request)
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
RequestId:09fef80e-e01e-0019-7dc8-e7faa8000000
Time:2021-12-02T22:03:42.3508142Z</Message><AuthenticationErrorDetail>sr is mandatory. Cannot be empty</AuthenticationErrorDetail></Error>
(base) HedayMac:block_blob_services heday1972$ python test_sas.py 
Client-Request-ID=d6295030-53bb-11ec-a992-5cf9388a50f8 Retry policy did not allow for a retry: Server-Timestamp=Thu, 02 Dec 2021 22:04:35 GMT, Server-Request-ID=2ada7f7e-401e-009c-0ac8-e7ad7d000000, HTTP status code=403, Exception=Server failed to authenticate the request. Make sure the value of Authorization header is formed correctly including the signature.<?xml version="1.0" encoding="utf-8"?><Error><Code>AuthenticationFailed</Code><Message>Server failed to authenticate the request. Make sure the value of Authorization header is formed correctly including the signature.RequestId:2ada7f7e-401e-009c-0ac8-e7ad7d000000Time:2021-12-02T22:04:36.0438377Z</Message><AuthenticationErrorDetail>sr is mandatory. Cannot be empty</AuthenticationErrorDetail></Error>.
Traceback (most recent call last):
  File "test_sas.py", line 18, in <module>
    service.create_container(container_name)
  File "/Users/heday1972/opt/anaconda3/lib/python3.8/site-packages/azure/storage/blob/baseblobservice.py", line 602, in create_container
    _dont_fail_on_exist(ex)
  File "/Users/heday1972/opt/anaconda3/lib/python3.8/site-packages/azure/storage/common/_error.py", line 101, in _dont_fail_on_exist
    raise error
  File "/Users/heday1972/opt/anaconda3/lib/python3.8/site-packages/azure/storage/blob/baseblobservice.py", line 599, in create_container
    self._perform_request(request)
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
RequestId:2ada7f7e-401e-009c-0ac8-e7ad7d000000
Time:2021-12-02T22:04:36.0438377Z</Message><AuthenticationErrorDetail>sr is mandatory. Cannot be empty</AuthenticationErrorDetail></Error>
(base) HedayMac:block_blob_services heday1972$ python test_sas.py         Traceback (most recent call last):
  File "test_sas.py", line 11, in <module>
    service = BlockBSlobService(account_name=account_name,account_key=account_key)
NameError: name 'BlockBSlobService' is not defined
(base) HedayMac:block_blob_services heday1972$ pip install azure-storage-blob
Requirement already satisfied: azure-storage-blob in /Users/heday1972/opt/anaconda3/lib/python3.8/site-packages (0.37.1)
Requirement already satisfied: azure-common>=1.1.5 in /Users/heday1972/opt/anaconda3/lib/python3.8/site-packages (from azure-storage-blob) (1.1.27)
Requirement already satisfied: futures in /Users/heday1972/opt/anaconda3/lib/python3.8/site-packages (from azure-storage-blob) (3.0.5)
Requirement already satisfied: cryptography in /Users/heday1972/opt/anaconda3/lib/python3.8/site-packages (from azure-storage-blob) (3.4.7)
Requirement already satisfied: azure-storage-nspkg>=2.0.0 in /Users/heday1972/opt/anaconda3/lib/python3.8/site-packages (from azure-storage-blob) (3.1.0)
Requirement already satisfied: python-dateutil in /Users/heday1972/opt/anaconda3/lib/python3.8/site-packages (from azure-storage-blob) (2.8.1)
Requirement already satisfied: azure-storage-common<0.38.0,>=0.37.1 in /Users/heday1972/opt/anaconda3/lib/python3.8/site-packages (from azure-storage-blob) (0.37.1)
Requirement already satisfied: requests in /Users/heday1972/opt/anaconda3/lib/python3.8/site-packages (from azure-storage-blob) (2.25.1)
Requirement already satisfied: azure-nspkg>=2.0.0 in /Users/heday1972/opt/anaconda3/lib/python3.8/site-packages (from azure-storage-nspkg>=2.0.0->azure-storage-blob) (3.0.2)
Requirement already satisfied: cffi>=1.12 in /Users/heday1972/opt/anaconda3/lib/python3.8/site-packages (from cryptography->azure-storage-blob) (1.14.5)
Requirement already satisfied: pycparser in /Users/heday1972/opt/anaconda3/lib/python3.8/site-packages (from cffi>=1.12->cryptography->azure-storage-blob) (2.20)
Requirement already satisfied: six>=1.5 in /Users/heday1972/opt/anaconda3/lib/python3.8/site-packages (from python-dateutil->azure-storage-blob) (1.15.0)
Requirement already satisfied: chardet<5,>=3.0.2 in /Users/heday1972/opt/anaconda3/lib/python3.8/site-packages (from requests->azure-storage-blob) (4.0.0)
Requirement already satisfied: urllib3<1.27,>=1.21.1 in /Users/heday1972/opt/anaconda3/lib/python3.8/site-packages (from requests->azure-storage-blob) (1.26.4)
Requirement already satisfied: idna<3,>=2.5 in /Users/heday1972/opt/anaconda3/lib/python3.8/site-packages (from requests->azure-storage-blob) (2.10)
Requirement already satisfied: certifi>=2017.4.17 in /Users/heday1972/opt/anaconda3/lib/python3.8/site-packages (from requests->azure-storage-blob) (2020.12.5)
(base) HedayMac:block_blob_services heday1972$ python test_sas.py         Traceback (most recent call last):
  File "test_sas.py", line 11, in <module>
    service = BlockBSlobService(account_name=account_name,account_key=account_key)
NameError: name 'BlockBSlobService' is not defined
(base) HedayMac:block_blob_services heday1972$ python test_sas.py 
sample_blob1
(base) HedayMac:block_blob_services heday1972$ python test_sas.py 
Traceback (most recent call last):
  File "test_sas.py", line 11, in <module>
    service = BlockBlobService(account_name=account_name,account_key=account_key)
NameError: name 'account_key' is not defined
(base) HedayMac:block_blob_services heday1972$ python test_sas.py 
sample_blob1
(base) HedayMac:block_blob_services heday1972$ python test_sas.py 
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
(base) HedayMac:block_blob_services heday1972$ python test_sas.py 
sample_blob1
(base) HedayMac:block_blob_services heday1972$ python test_sas.py 
Traceback (most recent call last):
  File "test_sas.py", line 24, in <module>
    for blob in blobs:
NameError: name 'blobs' is not defined
(base) HedayMac:block_blob_services heday1972$ python test_sas.py 
(base) HedayMac:block_blob_services heday1972$ python test_sas.py 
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
(base) HedayMac:block_blob_services heday1972$ python test_sas.py 
Client-Request-ID=70d98d1a-56c4-11ec-a902-5cf9388a50f8 Retry policy did not allow for a retry: Server-Timestamp=Mon, 06 Dec 2021 18:43:45 GMT, Server-Request-ID=d798fb40-e01e-0030-17d1-ea8cea000000, HTTP status code=403, Exception=Server failed to authenticate the request. Make sure the value of Authorization header is formed correctly including the signature.<?xml version="1.0" encoding="utf-8"?><Error><Code>AuthenticationFailed</Code><Message>Server failed to authenticate the request. Make sure the value of Authorization header is formed correctly including the signature.RequestId:d798fb40-e01e-0030-17d1-ea8cea000000Time:2021-12-06T18:43:45.3392373Z</Message><AuthenticationErrorDetail>sr is mandatory. Cannot be empty</AuthenticationErrorDetail></Error>.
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
RequestId:d798fb40-e01e-0030-17d1-ea8cea000000
Time:2021-12-06T18:43:45.3392373Z</Message><AuthenticationErrorDetail>sr is mandatory. Cannot be empty</AuthenticationErrorDetail></Error>
(base) HedayMac:block_blob_services heday1972$ python test_sas.py 
(base) HedayMac:block_blob_services heday1972$ python test_sas.py 
Client-Request-ID=d3f0e2e0-56c4-11ec-9156-5cf9388a50f8 Retry policy did not allow for a retry: Server-Timestamp=Mon, 06 Dec 2021 18:46:30 GMT, Server-Request-ID=f0e5bc17-001e-0013-50d1-eae321000000, HTTP status code=403, Exception=Server failed to authenticate the request. Make sure the value of Authorization header is formed correctly including the signature.<?xml version="1.0" encoding="utf-8"?><Error><Code>AuthenticationFailed</Code><Message>Server failed to authenticate the request. Make sure the value of Authorization header is formed correctly including the signature.RequestId:f0e5bc17-001e-0013-50d1-eae321000000Time:2021-12-06T18:46:31.4151910Z</Message><AuthenticationErrorDetail>sr is mandatory. Cannot be empty</AuthenticationErrorDetail></Error>.
Traceback (most recent call last):
  File "test_sas.py", line 18, in <module>
    service.create_container(container_name)
  File "/Users/heday1972/opt/anaconda3/lib/python3.8/site-packages/azure/storage/blob/baseblobservice.py", line 602, in create_container
    _dont_fail_on_exist(ex)
  File "/Users/heday1972/opt/anaconda3/lib/python3.8/site-packages/azure/storage/common/_error.py", line 101, in _dont_fail_on_exist
    raise error
  File "/Users/heday1972/opt/anaconda3/lib/python3.8/site-packages/azure/storage/blob/baseblobservice.py", line 599, in create_container
    self._perform_request(request)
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
RequestId:f0e5bc17-001e-0013-50d1-eae321000000
Time:2021-12-06T18:46:31.4151910Z</Message><AuthenticationErrorDetail>sr is mandatory. Cannot be empty</AuthenticationErrorDetail></Error>
(base) HedayMac:block_blob_services heday1972$ python test_sas.py 
Client-Request-ID=e5270012-56c4-11ec-b662-5cf9388a50f8 Retry policy did not allow for a retry: Server-Timestamp=Mon, 06 Dec 2021 18:46:59 GMT, Server-Request-ID=8fe6ea44-f01e-0006-33d1-ea21b8000000, HTTP status code=409, Exception=The specified container already exists.<?xml version="1.0" encoding="utf-8"?><Error><Code>ContainerAlreadyExists</Code><Message>The specified container already exists.RequestId:8fe6ea44-f01e-0006-33d1-ea21b8000000Time:2021-12-06T18:47:00.4569812Z</Message></Error>.
(base) HedayMac:block_blob_services heday1972$ python test_sas.py 
Client-Request-ID=02e10f94-56c5-11ec-a8e9-5cf9388a50f8 Retry policy did not allow for a retry: Server-Timestamp=Mon, 06 Dec 2021 18:47:49 GMT, Server-Request-ID=75fd623d-801e-0020-64d1-eaba0c000000, HTTP status code=409, Exception=The specified container is being deleted. Try operation later.<?xml version="1.0" encoding="utf-8"?><Error><Code>ContainerBeingDeleted</Code><Message>The specified container is being deleted. Try operation later.RequestId:75fd623d-801e-0020-64d1-eaba0c000000Time:2021-12-06T18:47:50.1725503Z</Message></Error>.
(base) HedayMac:block_blob_services heday1972$ python test_sas.py 
Client-Request-ID=0a0709ae-56c5-11ec-8e5b-5cf9388a50f8 Retry policy did not allow for a retry: Server-Timestamp=Mon, 06 Dec 2021 18:48:01 GMT, Server-Request-ID=0fc5413d-b01e-0067-43d1-ea6567000000, HTTP status code=409, Exception=The specified container is being deleted. Try operation later.<?xml version="1.0" encoding="utf-8"?><Error><Code>ContainerBeingDeleted</Code><Message>The specified container is being deleted. Try operation later.RequestId:0fc5413d-b01e-0067-43d1-ea6567000000Time:2021-12-06T18:48:02.1680673Z</Message></Error>.
(base) HedayMac:block_blob_services heday1972$ python test_sas.py 
Client-Request-ID=110a196c-56c5-11ec-8b72-5cf9388a50f8 Retry policy did not allow for a retry: Server-Timestamp=Mon, 06 Dec 2021 18:48:13 GMT, Server-Request-ID=bce58cb5-f01e-00ac-01d1-eaf757000000, HTTP status code=409, Exception=The specified container is being deleted. Try operation later.<?xml version="1.0" encoding="utf-8"?><Error><Code>ContainerBeingDeleted</Code><Message>The specified container is being deleted. Try operation later.RequestId:bce58cb5-f01e-00ac-01d1-eaf757000000Time:2021-12-06T18:48:13.9321917Z</Message></Error>.
(base) HedayMac:block_blob_services heday1972$ python test_sas.py 
(base) HedayMac:block_blob_services heday1972$ python test_sas.py 
Client-Request-ID=34514792-56c5-11ec-beab-5cf9388a50f8 Retry policy did not allow for a retry: Server-Timestamp=Mon, 06 Dec 2021 18:49:12 GMT, Server-Request-ID=c6120b23-801e-0046-67d1-ea0856000000, HTTP status code=403, Exception=Server failed to authenticate the request. Make sure the value of Authorization header is formed correctly including the signature.<?xml version="1.0" encoding="utf-8"?><Error><Code>AuthenticationFailed</Code><Message>Server failed to authenticate the request. Make sure the value of Authorization header is formed correctly including the signature.RequestId:c6120b23-801e-0046-67d1-ea0856000000Time:2021-12-06T18:49:13.1187635Z</Message><AuthenticationErrorDetail>sr is mandatory. Cannot be empty</AuthenticationErrorDetail></Error>.
Traceback (most recent call last):
  File "test_sas.py", line 20, in <module>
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
RequestId:c6120b23-801e-0046-67d1-ea0856000000
Time:2021-12-06T18:49:13.1187635Z</Message><AuthenticationErrorDetail>sr is mandatory. Cannot be empty</AuthenticationErrorDetail></Error>
(base) HedayMac:block_blob_services heday1972$ python test_sas.py 
(base) HedayMac:block_blob_services heday1972$ python test_sas.py 
Client-Request-ID=522887f8-56c5-11ec-aab5-5cf9388a50f8 Retry policy did not allow for a retry: Server-Timestamp=Mon, 06 Dec 2021 18:50:02 GMT, Server-Request-ID=e7ebea4c-a01e-0015-06d2-ea1459000000, HTTP status code=403, Exception=Server failed to authenticate the request. Make sure the value of Authorization header is formed correctly including the signature.<?xml version="1.0" encoding="utf-8"?><Error><Code>AuthenticationFailed</Code><Message>Server failed to authenticate the request. Make sure the value of Authorization header is formed correctly including the signature.RequestId:e7ebea4c-a01e-0015-06d2-ea1459000000Time:2021-12-06T18:50:03.3565969Z</Message><AuthenticationErrorDetail>sr is mandatory. Cannot be empty</AuthenticationErrorDetail></Error>.
Traceback (most recent call last):
  File "test_sas.py", line 21, in <module>
    service.get_blob_to_path(container_name,blob_name,'download.png')
  File "/Users/heday1972/opt/anaconda3/lib/python3.8/site-packages/azure/storage/blob/baseblobservice.py", line 1769, in get_blob_to_path
    blob = self.get_blob_to_stream(
  File "/Users/heday1972/opt/anaconda3/lib/python3.8/site-packages/azure/storage/blob/baseblobservice.py", line 1967, in get_blob_to_stream
    raise ex
  File "/Users/heday1972/opt/anaconda3/lib/python3.8/site-packages/azure/storage/blob/baseblobservice.py", line 1923, in get_blob_to_stream
    blob = self._get_blob(container_name,
  File "/Users/heday1972/opt/anaconda3/lib/python3.8/site-packages/azure/storage/blob/baseblobservice.py", line 1658, in _get_blob
    return self._perform_request(request, _parse_blob,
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
RequestId:e7ebea4c-a01e-0015-06d2-ea1459000000
Time:2021-12-06T18:50:03.3565969Z</Message><AuthenticationErrorDetail>sr is mandatory. Cannot be empty</AuthenticationErrorDetail></Error>
(base) HedayMac:block_blob_services heday1972$ python test_sas.py 
(base) HedayMac:block_blob_services heday1972$ python test_sas.py 
Client-Request-ID=6c7a6158-56c5-11ec-92fb-5cf9388a50f8 Retry policy did not allow for a retry: Server-Timestamp=Mon, 06 Dec 2021 18:50:46 GMT, Server-Request-ID=ab47b645-f01e-00a7-39d2-eaef23000000, HTTP status code=403, Exception=Server failed to authenticate the request. Make sure the value of Authorization header is formed correctly including the signature.<?xml version="1.0" encoding="utf-8"?><Error><Code>AuthenticationFailed</Code><Message>Server failed to authenticate the request. Make sure the value of Authorization header is formed correctly including the signature.RequestId:ab47b645-f01e-00a7-39d2-eaef23000000Time:2021-12-06T18:50:47.3437595Z</Message><AuthenticationErrorDetail>sr is mandatory. Cannot be empty</AuthenticationErrorDetail></Error>.
Traceback (most recent call last):
  File "test_sas.py", line 27, in <module>
    service.delete_blob(container_name, blob_name)
  File "/Users/heday1972/opt/anaconda3/lib/python3.8/site-packages/azure/storage/blob/baseblobservice.py", line 3171, in delete_blob
    self._perform_request(request)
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
RequestId:ab47b645-f01e-00a7-39d2-eaef23000000
Time:2021-12-06T18:50:47.3437595Z</Message><AuthenticationErrorDetail>sr is mandatory. Cannot be empty</AuthenticationErrorDetail></Error>
(base) HedayMac:block_blob_services heday1972$ python test_sas.py 
(base) HedayMac:block_blob_services heday1972$ 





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