リージョナルVNET統合機能について - 出力経路のロックダウン(Egress Lockdown)
https://www.youtube.com/watch?v=tP8uQ6WgFAM&t=2323s

38分43秒から
WEBSITE_VNET_ROUTE_ALL　= １

Azure Functions のネットワークについてよく寄せられる質問
https://docs.microsoft.com/ja-jp/azure/azure-functions/functions-networking-faq

Functions で静的 IP を設定するにはどうすればいいですか?
https://docs.microsoft.com/ja-jp/azure/azure-functions/functions-networking-faq#functions-----ip-------------------

チュートリアル: Azure 仮想ネットワーク NAT ゲートウェイを使用して Azure Functions の送信 IP を制御する
https://docs.microsoft.com/ja-jp/azure/azure-functions/functions-how-to-use-nat-gateway

https://docs.microsoft.com/ja-jp/azure/azure-functions/functions-how-to-use-nat-gateway#update-function-configuration

アプリケーション設定 WEBSITE_VNET_ROUTE_ALL を追加し、値を 1 に設定する必要があります。 この設定により、送信トラフィックは仮想ネットワークおよび関連する NAT ゲートウェイを通過するように強制されます。 

https://docs.microsoft.com/ja-jp/azure/app-service/overview-vnet-integration

関数アプリの送信 IP アドレス
https://docs.microsoft.com/ja-jp/azure/azure-functions/ip-addresses?tabs=portal
日本語版の翻訳ではなく、英語の原文を確かめよ
https://docs.microsoft.com/en-us/azure/azure-functions/ip-addresses?tabs=portal
