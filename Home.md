# AwsKata

AWS適合startup，全新的世界，重新開始建立
Drobox 就是簡單，有用
Pinterest服務，$52/h  $17/h，省了71%的成本
* airbnb
** Pretty much any time we can use and AWS service to solve a problem, we will so we do not have to solve that problem ourselves

* redmart
** MVP: Magento 1.5.1 Running on a signel instance
** RedMart is not so much a retail company as it is a technology company focused on retail

*GrapTaxi
** Now we can truly focus on growing our business


Idea -> MVP -> Scale
burbn: location-based mobile app.
odeo: site to create & share podcasts
Step1: $0    DNS -> LBS -> EC2 -> RDS 這樣的MVP是免費的！
Step2: $15   MVP完成了！上線以後需要HA架構，只要在EC2加一台
Setp2: $250  一段時間後，擴展了業務，平均花費$250

所以可以專注在改善自己的服務上，而不是網路架構
- RDS Database並不是服務上差異化的部分
- S3  99.999999999%的可用度

# Serviceless 
* Lambda 是無狀態的，- Two Tier architechure : 沒有server，client直接透過CloudFront存取s3。
* DynamoDB NoSQL，速度非常快10ms內，無限制大小
* 從aws cli 上面，上傳應用程式，放到s3上面。每個檔案會一個連結
* 進入之後，提供一個login的js，送出請求以後，就會從DynamoDB傳回資料以及token
* 可以上傳一個圖片到S3裡面，觸發lambda執行縮圖動作，存在另一個s3檔案裡
* Lamba function 功能可以寫code去執行。例如一個按鈕可以觸發一個lambda function。還可以同時觸發SNS服務


# Track2 IoT
* aws提供csdk來存取aws的資源，包含了直接存取DynamoDB SNS Kenisis
* aws cli也可以建立DB
* Leankit 
** Demo


