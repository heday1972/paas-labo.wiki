1. お客様が既に使用している方法
Package: Microsoft.Azure.Cosmos.Table v1.0.8
Take()で指定件数を取得可能。

2. お客様が代替を検討している方法(今回問合せ)
Package: Azure.Data.Tables v12.3.0

Query, QueryAsyncなど
＄topを含め、$filter以外のクエリオプションを引数に受け取らないため、Takeに代わる方法はない。

上記以外に実現可能な方法として、下記の3, 4の方法がございます。
以下、3, 4の方法であれば、1件を含む指定件数の取得が可能であるが、
今回問い合わせはv12.3.0で１件取得する方法とは実装方法が異なりますので、公開情報を元にいただく必要があります。

だとすると、お客様が期待されている回答そのものとは異なるのでないか。

3. ASP.NET Web API 2 (C#) 　ODataクエリオプションサポート

$top
$filter
$orderby
$orderby with $top
$skip

$Top オプションは、返されるエントリの最大数を指定し、$skip オプションはスキップするエントリの数を指定します。 前の例では、21 ~ 30 のエントリをフェッチします。

4. Package: Microsoft.OData.Client v7.9.0
DataServiceQuery<TElement> Class

There are mainly 2 ways to add Query Options to a DataServiceQuery

Using AddQueryOption method.
Using strongly typed C# LINQ query methods.

（日本語訳）
DataServiceQueryにクエリオプションを追加するには、主に2つの方法があります。
AddQueryOptionメソッドを使用します。強く型付けされたC＃LINQクエリメソッドを使用します。



https://github.com/Azure/Azure-Functions/issues/1044

https://www.infoq.com/news/2013/02/queryable-api/

https://docs.microsoft.com/ja-jp/rest/api/storageservices/writing-linq-queries-against-the-table-service

https://blog.shibayan.jp/entry/20200912/1599914957


https://stackoverflow.com/questions/50682489/retrieve-top-n-records-from-azure-table-storage-with-net-core
https://stackoverflow.com/questions/68772240/how-to-filter-the-query-result-for-pagination-in-tableclient-queryasync-azure

https://stackoverflow.com/questions/64217096/fetch-top-n-rows-from-azure-table?rq=1

https://github.com/Azure-Samples/storage-table-dotnet-getting-started/blob/master/TableStorage/AdvancedSamples.cs
https://maku.blog/p/xyzwod2/

https://docs.microsoft.com/ja-jp/learn/modules/store-access-data-cosmos-table-api/
git clone https://github.com/MicrosoftDocs/mslearn-store-access-data-cosmos-table-api lensesapp

https://github.com/Azure/azure-storage-python/search?p=1&q=sas_token

# SASによる認証
sas='??sv=2020-08-04&ss=bfqt&srt=sco&sp=rwdlacupitfx&se=2021-12-09T18:48:12Z&st=2021-12-06T10:48:12Z&spr=https&sig=SND6ZPrJyKrMY7mUJldeByyLlsaqgnnoYviceY6Ze14%3D'
sas='???sv=2020-08-04&ss=bfqt&srt=sco&sp=rwdlacupitfx&se=2021-12-09T18:48:12Z&st=2021-12-06T10:48:12Z&spr=https&sig=SND6ZPrJyKrMY7mUJldeByyLlsaqgnnoYviceY6Ze14%3D'


(base) HedayMac:block_blob_services heday1972$ python test_sas.py 
Client-Request-ID=096bff1c-56df-11ec-959b-5cf9388a50f8 Retry policy did not allow for a retry: Server-Timestamp=Mon, 06 Dec 2021 21:54:08 GMT, Server-Request-ID=69524af6-601e-008b-2aeb-ea6d1e000000, HTTP status code=403, Exception=Server failed to authenticate the request. Make sure the value of Authorization header is formed correctly including the signature.<?xml version="1.0" encoding="utf-8"?><Error><Code>AuthenticationFailed</Code><Message>Server failed to authenticate the request. Make sure the value of Authorization header is formed correctly including the signature.RequestId:69524af6-601e-008b-2aeb-ea6d1e000000Time:2021-12-06T21:54:08.0528917Z</Message><AuthenticationErrorDetail>sr is mandatory. Cannot be empty</AuthenticationErrorDetail></Error>.
Traceback (most recent call last):
  File "test_sas.py", line 24, in <module>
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
RequestId:69524af6-601e-008b-2aeb-ea6d1e000000
Time:2021-12-06T21:54:08.0528917Z</Message><AuthenticationErrorDetail>sr is mandatory. Cannot be empty</AuthenticationErrorDetail></Error>

=========
Error while Creating container 
=========

(base) HedayMac:block_blob_services heday1972$ python test_sas.py 
Client-Request-ID=9af20136-56ce-11ec-81de-5cf9388a50f8 Retry policy did not allow for a retry: Server-Timestamp=Mon, 06 Dec 2021 19:56:30 GMT, Server-Request-ID=82302c98-d01e-0011-61db-eae1db000000, HTTP status code=403, Exception=Server failed to authenticate the request. Make sure the value of Authorization header is formed correctly including the signature.<?xml version="1.0" encoding="utf-8"?><Error><Code>AuthenticationFailed</Code><Message>Server failed to authenticate the request. Make sure the value of Authorization header is formed correctly including the signature.RequestId:82302c98-d01e-0011-61db-eae1db000000Time:2021-12-06T19:56:30.8885285Z</Message><AuthenticationErrorDetail>sr is mandatory. Cannot be empty</AuthenticationErrorDetail></Error>.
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
RequestId:82302c98-d01e-0011-61db-eae1db000000
Time:2021-12-06T19:56:30.8885285Z</Message><AuthenticationErrorDetail>sr is mandatory. Cannot be empty</AuthenticationErrorDetail></Error>


=========
Error while listing blobs 
=========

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

=========
Error while Creating blob
=========

(base) HedayMac:block_blob_services heday1972$ python test_sas.py 
Client-Request-ID=1c168480-56cf-11ec-9800-5cf9388a50f8 Retry policy did not allow for a retry: Server-Timestamp=Mon, 06 Dec 2021 20:00:07 GMT, Server-Request-ID=b05b545d-401e-0072-09db-eaa7fe000000, HTTP status code=403, Exception=Server failed to authenticate the request. Make sure the value of Authorization header is formed correctly including the signature.<?xml version="1.0" encoding="utf-8"?><Error><Code>AuthenticationFailed</Code><Message>Server failed to authenticate the request. Make sure the value of Authorization header is formed correctly including the signature.RequestId:b05b545d-401e-0072-09db-eaa7fe000000Time:2021-12-06T20:00:07.4262353Z</Message><AuthenticationErrorDetail>sr is mandatory. Cannot be empty</AuthenticationErrorDetail></Error>.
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
RequestId:b05b545d-401e-0072-09db-eaa7fe000000
Time:2021-12-06T20:00:07.4262353Z</Message><AuthenticationErrorDetail>sr is mandatory. Cannot be empty</AuthenticationErrorDetail></Error>
(base) HedayMac:block_blob_services heday1972$ 



=========
Error while downloading blob 
=========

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

=========
Error while deleting blob
=========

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


=====================================
test_sas.py
=====================================
from azure.storage.blob import BlockBlobService
from azure.storage.blob import PublicAccess

account_name='htkh20211101'
container_name='testcontainer'
file_path='sample.png'
blob_name='sample_blob1'

# アカウントキーによる認証
account_key='SKF9mklViwQAQmrkbH4FjXWcJYBYcphw66kWlUXNVmLWRQEnZEtRsk1fPsomQtNwbZgZFsRO4TkMKciYy/yKnew=='
#service = BlockBlobService(account_name=account_name,account_key=account_key)

# SASによる認証
sas='?sv=2020-08-04&ss=bfqt&srt=sco&sp=rwdlacupitfx&se=2021-12-09T18:48:12Z&st=2021-12-06T10:48:12Z&spr=https&sig=SND6ZPrJyKrMY7mUJldeByyLlsaqgnnoYviceY6Ze14%3D'
#sas='sp=r&st=2021-12-02T21:29:22Z&se=2021-12-03T05:29:22Z&spr=https&sv=2020-08-04&sr=b&sig=w4Feryhc7htcvH1tnQjyH%2BfXUZT%2BSXPalXXoZOUbfDY%3D'
service = BlockBlobService(account_name=account_name,sas_token=sas)

service.create_container(container_name)

#service.create_blob_from_path(container_name,'sample_blob1',file_path)
#service.get_blob_to_path(container_name,blob_name,'download.png')

#blobs = service.list_blobs(container_name)
#for blob in blobs:
#    print(blob.name)

#service.delete_blob(container_name, blob_name)

=====================================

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