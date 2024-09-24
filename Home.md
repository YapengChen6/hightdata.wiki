# 实验二 索引&文档操作 1
### 实验内容： 
1. Elasticsearch 安装IK分词器
2. Elasticsearch 索引操作训练
3. Elasticsearch 文档操作训练
4. Elasticsearch 高级查询与DSL训练
### 实验目标： 
1. 掌握Elasticsearch 安装IK分词器安装方法
2. 掌握Elasticsearch 索引操作方法
3. 掌握Elasticsearch 文档操作训练
4. Elasticsearch 高级查询与DSL训练
### 作业内容：
1. 完成任务一
2. 完成任务二
3. 完成任务三
## 1. 创建索引
### 1.1 用户信息 (User Information) 索引
PUT /UserInformation  
{  
  "mappings": {
    "properties": {
      "user_id":           { "type": "keyword" },  
      "name":              { "type": "text" },  
      "email":             { "type": "keyword" },  
      "date_of_birth":     { "type": "date" },  
      "gender":            { "type": "keyword" },  
      "address":           { "type": "text" },  
      "phone_number":      { "type": "keyword" },  
      "registration_date": { "type": "date" },  
      "last_login":        { "type": "date" },  
      "status":            { "type": "keyword" }  
    }  
  }  
}

### 运行结果
![运行结果](C:\迅雷下载\高级数据库\作业\实验二\图一.png)

### 1.2  产品目录 (productcatalog) 索引  
PUT /productcatalog
{  
  "mappings": {  
    "properties": {  
      "product_id":     { "type": "keyword" },  
      "name":           { "type": "text" },  
      "description":    { "type": "text" },  
      "category":       { "type": "keyword" },  
      "price":          { "type": "double" },  
      "stock_quantity": { "type": "integer" },  
      "supplier":       { "type": "keyword" },  
      "release_date":   { "type": "date" },  
      "tags":           { "type": "keyword" },  
      "rating":         { "type": "float" }  
    }  
  }  
}  
### 运行结果
![运行结果](C:\迅雷下载\高级数据库\作业\实验二\图二.png)
### 1.3 订单目录 (orderrecords) 索引
PUT /orderrecords  
{  
  "mappings": {  
    "properties": {  
      "order_id":         { "type": "keyword" },  
      "customer_id":      { "type": "keyword" },  
      "order_date":       { "type": "date" },  
      "status":           { "type": "keyword" },  
      "total_amount":     { "type": "double" },  
      "items": {  
        "type":       "nested",  
        "properties": {  
          "product_id": { "type": "keyword" },  
          "quantity":   { "type": "integer" },  
          "price":      { "type": "double" }  
        }  
      },  
      "shipping_address": { "type": "text" },  
      "payment_method":   { "type": "keyword" },  
      "shipping_date":    { "type": "date" },  
      "delivery_date":    { "type": "date" }  
    }  
  }  
}  
### 运行结果  
![运行结果](C:\迅雷下载\高级数据库\作业\实验二\图三.png)
## 2. 转换导入格式  
(使用kimi转化)  
### 2.1 用户信息数据  
POST /_bulk?refresh
{"index":{"_index":"userinformation","_id":"001"}}
{"user_id":"001","name":"Alice Johnson","email":"alice.johnson@example.com","date_of_birth":"1990-05-15","gender":"female","address":"123 Main St, Anytown, USA","phone_number":"123-456-7890","registration_date":"2023-01-15","last_login":"2024-09-01","status":"active"}
{"index":{"_index":"userinformation","_id":"002"}}
{"user_id":"002","name":"Bob Smith","email":"bob.smith@example.com","date_of_birth":"1985-08-20","gender":"male","address":"456 Elm St, Othertown, USA","phone_number":"234-567-8901","registration_date":"2023-02-20","last_login":"2024-08-25","status":"active"}
{"index":{"_index":"userinformation","_id":"003"}}
{"user_id":"003","name":"Charlie Brown","email":"charlie.brown@example.com","date_of_birth":"1992-11-30","gender":"male","address":"789 Maple Ave, Sometown, USA","phone_number":"345-678-9012","registration_date":"2023-03-10","last_login":"2024-09-05","status":"inactive"}
{"index":{"_index":"userinformation","_id":"004"}}
{"user_id":"004","name":"David Wilson","email":"david.wilson@example.com","date_of_birth":"1988-02-14","gender":"male","address":"101 Oak St, Anycity, USA","phone_number":"456-789-0123","registration_date":"2023-04-05","last_login":"2024-08-30","status":"active"}
{"index":{"_index":"userinformation","_id":"005"}}
{"user_id":"005","name":"Eve Davis","email":"eve.davis@example.com","date_of_birth":"1995-07-22","gender":"female","address":"202 Pine St, Otherville, USA","phone_number":"567-890-1234","registration_date":"2023-05-18","last_login":"2024-09-02","status":"active"}
{"index":{"_index":"userinformation","_id":"006"}}
{"user_id":"006","name":"Frank Miller","email":"frank.miller@example.com","date_of_birth":"1991-10-05","gender":"male","address":"303 Cedar Rd, Newtown, USA","phone_number":"678-901-2345","registration_date":"2023-06-22","last_login":"2024-09-03","status":"active"}
{"index":{"_index":"userinformation","_id":"007"}}
{"user_id":"007","name":"Grace Lee","email":"grace.lee@example.com","date_of_birth":"1989-04-17","gender":"female","address":"404 Birch Ln, Oldtown, USA","phone_number":"789-012-3456","registration_date":"2023-07-30","last_login":"2024-09-04","status":"inactive"}
{"index":{"_index":"userinformation","_id":"008"}}
{"user_id":"008","name":"Hannah White","email":"hannah.white@example.com","date_of_birth":"1993-12-25","gender":"female","address":"505 Spruce St, Littletown, USA","phone_number":"890-123-4567","registration_date":"2023-08-15","last_login":"2024-09-06","status":"active"}
{"index":{"_index":"userinformation","_id":"009"}}
{"user_id":"009","name":"Ivy Green","email":"ivy.green@example.com","date_of_birth":"1994-03-03","gender":"female","address":"606 Willow Ave, Bigcity, USA","phone_number":"901-234-5678","registration_date":"2023-09-01","last_login":"2024-09-07","status":"active"}
{"index":{"_index":"userinformation","_id":"010"}}
{"user_id":"010","name":"Jack Black","email":"jack.black@example.com","date_of_birth":"1987-06-18","gender":"male","address":"707 Poplar Dr, Smalltown, USA","phone_number":"012-345-6789","registration_date":"2023-10-10","last_login":"2024-09-08","status":"inactive"}
{"index":{"_index":"userinformation","_id":"011"}}
{"user_id":"011","name":"Karen Adams","email":"karen.adams@example.com","date_of_birth":"1990-09-21","gender":"female","address":"808 Chestnut Blvd, Metropolis, USA","phone_number":"123-456-7890","registration_date":"2023-11-25","last_login":"2024-09-09","status":"active"}
{"index":{"_index":"userinformation","_id":"012"}}
{"user_id":"012","name":"Leo King","email":"leo.king@example.com","date_of_birth":"1986-01-12","gender":"male","address":"909 Ash Ct, Villagetown, USA","phone_number":"234-567-8901","registration_date":"2023-12-05","last_login":"2024-09-10","status":"active"}
{"index":{"_index":"userinformation","_id":"013"}}
{"user_id":"013","name":"Mia Moore","email":"mia.moore@example.com","date_of_birth":"1992-02-28","gender":"female","address":"1010 Fir Ln, Hamlet, USA","phone_number":"345-678-9012","registration_date":"2024-01-10","last_login":"2024-09-11","status":"inactive"}
{"index":{"_index":"userinformation","_id":"014"}}
{"user_id":"014","name":"Nina Scott","email":"nina.scott@example.com","date_of_birth":"1988-05-05","gender":"female","address":"1111 Cypress St, Township, USA","phone_number":"456-789-0123","registration_date":"2024-02-14","last_login":"2024-09-12","status":"active"}
{"index":{"_index":"userinformation","_id":"015"}}
{"user_id":"015","name":"Oscar Turner","email":"oscar.turner@example.com","date_of_birth":"1991-07-19","gender":"male","address":"1212 Redwood Rd, Cityville, USA","phone_number":"567-890-1234","registration_date":"2024-03-20","last_login":"2024-09-13","status":"active"}
{"index":{"_index":"userinformation","_id":"016"}}
{"user_id":"016","name":"Paul Walker","email":"paul.walker@example.com","date_of_birth":"1989-10-10","gender":"male","address":"1313 Cherry Ave, Urbantown, USA","phone_number":"678-901-2345","registration_date":"2024-04-25","last_login":"2024-09-14","status":"inactive"}
{"index":{"_index":"userinformation","_id":"017"}}
{"user_id":"017","name":"Quinn Hughes","email":"quinn.hughes@example.com","date_of_birth":"1993-11-11","gender":"male","address":"1414 Beech St, Suburbia, USA","phone_number":"789-012-3456","registration_date":"2024-05-30","last_login":"2024-09-15","status":"active"}
{"index":{"_index":"userinformation","_id":"018"}}
{"user_id":"018","name":"Rose Hall","email":"rose.hall@example.com","date_of_birth":"1990-03-22","gender":"female","address":"1515 Palm Dr, Downtown, USA","phone_number":"890-123-4567","registration_date":"2024-06-15","last_login":"2024-09-16","status":"active"}
{"index":{"_index":"userinformation","_id":"019"}}
{"user_id":"019","name":"Steve Young","email":"steve.young@example.com","date_of_birth":"1987-09-09","gender":"male","address":"1616 Pine St, Uptown, USA","phone_number":"901-234-5678","registration_date":"2024-07-20","last_login":"2024-09-17","status":"inactive"}
{"index":{"_index":"userinformation","_id":"020"}}
{"user_id":"020","name":"Tina Brown","email":"tina.brown@example.com","date_of_birth":"1994-12-12","gender":"female","address":"1717 Maple Ave, Seaside, USA","phone_number":"012-345-6789","registration_date":"2024-08-10","last_login":"2024-09-18","status":"active"}
### 运行结果
![运行结果](C:\迅雷下载\高级数据库\作业\实验二\图四.png)
查看插入情况  
GET /userinformation/_search  
{  
  "query": {  
    "match_all": {}  
  }  
}  
![查看情况](C:\迅雷下载\高级数据库\作业\实验二\图五.png)
### 2.2产品目录  
POST /_bulk?refresh
{"index":{"_index":"productcatalog","_id":"P001"}}
{"product_id":"P001","name":"Wireless Mouse","description":"A high precision wireless mouse with ergonomic design.","category":"Electronics","price":29.99,"stock_quantity":150,"supplier":"TechCorp","release_date":"2023-01-15","tags":["wireless","mouse","electronics"],"rating":4.5}
{"index":{"_index":"productcatalog","_id":"P002"}}
{"product_id":"P002","name":"Bluetooth Speaker","description":"Portable Bluetooth speaker with excellent sound quality.","category":"Audio","price":49.99,"stock_quantity":200,"supplier":"SoundWave","release_date":"2023-02-20","tags":["bluetooth","speaker","audio"],"rating":4.7}
{"index":{"_index":"productcatalog","_id":"P003"}}
{"product_id":"P003","name":"Smartphone Stand","description":"Adjustable smartphone stand for hands-free viewing.","category":"Accessories","price":15.99,"stock_quantity":300,"supplier":"GadgetPlus","release_date":"2023-03-10","tags":["smartphone","stand","accessories"],"rating":4.3}
{"index":{"_index":"productcatalog","_id":"P004"}}
{"product_id":"P004","name":"USB-C Charger","description":"Fast charging USB-C charger compatible with most devices.","category":"Chargers","price":19.99,"stock_quantity":250,"supplier":"ChargeMaster","release_date":"2023-04-05","tags":["usb-c","charger","electronics"],"rating":4.6}
{"index":{"_index":"productcatalog","_id":"P005"}}
{"product_id":"P005","name":"Noise Cancelling Headphones","description":"Over-ear headphones with active noise cancellation.","category":"Audio","price":89.99,"stock_quantity":100,"supplier":"AudioTech","release_date":"2023-05-18","tags":["noise cancelling","headphones","audio"],"rating":4.8}
{"index":{"_index":"productcatalog","_id":"P006"}}
{"product_id":"P006","name":"4K Monitor","description":"Ultra HD 4K monitor with stunning display quality.","category":"Monitors","price":299.99,"stock_quantity":80,"supplier":"ViewPerfect","release_date":"2023-06-22","tags":["4k","monitor","electronics"],"rating":4.9}
{"index":{"_index":"productcatalog","_id":"P007"}}
{"product_id":"P007","name":"Gaming Keyboard","description":"Mechanical keyboard with customizable RGB lighting.","category":"Gaming","price":59.99,"stock_quantity":120,"supplier":"GameGear","release_date":"2023-07-30","tags":["gaming","keyboard","electronics"],"rating":4.4}
{"index":{"_index":"productcatalog","_id":"P008"}}
{"product_id":"P008","name":"Fitness Tracker","description":"Smart fitness tracker with heart rate monitor.","category":"Wearables","price":39.99,"stock_quantity":180,"supplier":"FitLife","release_date":"2023-08-15","tags":["fitness","tracker","wearables"],"rating":4.2}
{"index":{"_index":"productcatalog","_id":"P009"}}
{"product_id":"P009","name":"Electric Toothbrush","description":"Rechargeable electric toothbrush with multiple modes.","category":"Personal Care","price":34.99,"stock_quantity":140,"supplier":"SmileBright","release_date":"2023-09-01","tags":["electric","toothbrush","personal care"],"rating":4.5}
{"index":{"_index":"productcatalog","_id":"P010"}}
{"product_id":"P010","name":"Smart Thermostat","description":"Wi-Fi enabled smart thermostat with energy saving features.","category":"Home Automation","price":129.99,"stock_quantity":90,"supplier":"HomeSmart","release_date":"2023-10-10","tags":["smart","thermostat","home automation"],"rating":4.7}
{"index":{"_index":"productcatalog","_id":"P011"}}
{"product_id":"P011","name":"LED Desk Lamp","description":"Adjustable LED desk lamp with touch control.","category":"Lighting","price":24.99,"stock_quantity":160,"supplier":"BrightLight","release_date":"2023-11-25","tags":["led","desk lamp","lighting"],"rating":4.3}
{"index":{"_index":"productcatalog","_id":"P012"}}
{"product_id":"P012","name":"Portable Hard Drive","description":"1TB portable hard drive with fast data transfer.","category":"Storage","price":64.99,"stock_quantity":110,"supplier":"DataSafe","release_date":"2023-12-05","tags":["portable","hard drive","storage"],"rating":4.6}
{"index":{"_index":"productcatalog","_id":"P013"}}
{"product_id":"P013","name":"Coffee Maker","description":"Automatic coffee maker with programmable settings.","category":"Kitchen Appliances","price":79.99,"stock_quantity":130,"supplier":"BrewMaster","release_date":"2024-01-10","tags":["coffee","maker","appliances"],"rating":4.4}
{"index":{"_index":"productcatalog","_id":"P014"}}
{"product_id":"P014","name":"Smart Light Bulb","description":"Color changing smart light bulb with app control.","category":"Lighting","price":14.99,"stock_quantity":220,"supplier":"LightSmart","release_date":"2024-02-14","tags":["smart","light bulb","lighting"],"rating":4.2}
{"index":{"_index":"productcatalog","_id":"P015"}}
{"product_id":"P015","name":"Electric Kettle","description":"Quick boil electric kettle with auto shut-off.","category":"Kitchen Appliances","price":29.99,"stock_quantity":170,"supplier":"QuickBoil","release_date":"2024-03-20","tags":["electric","kettle","appliances"],"rating":4.5}
{"index":{"_index":"productcatalog","_id":"P016"}}
{"product_id":"P016","name":"Robot Vacuum","description":"Smart robot vacuum cleaner with scheduling features.","category":"Home Appliances","price":199.99,"stock_quantity":60,"supplier":"CleanBot","release_date":"2024-04-25","tags":["robot","vacuum","home appliances"],"rating":4.8}
{"index":{"_index":"productcatalog","_id":"P017"}}
{"product_id":"P017","name":"Digital Camera","description":"Compact digital camera with high resolution.","category":"Photography","price":149.99,"stock_quantity":95,"supplier":"PhotoSnap","release_date":"2024-05-30","tags":["digital","camera","photography"],"rating":4.7}
{"index":{"_index":"productcatalog","_id":"P018"}}
{"product_id":"P018","name":"Smartwatch","description":"Feature-rich smartwatch with fitness tracking.","category":"Wearables","price":99.99,"stock_quantity":140,"supplier":"WristTech","release_date":"2024-06-15","tags":["smartwatch","wearables","fitness"],"rating":4.4}
{"index":{"_index":"productcatalog","_id":"P019"}}
{"product_id":"P019","name":"Air Fryer","description":"Healthier cooking with a digital air fryer.","category":"Kitchen Appliances","price":89.99,"stock_quantity":115,"supplier":"HealthyCook","release_date":"2024-07-20","tags":["air fryer","kitchen","appliances"],"rating":4.6}
{"index":{"_index":"productcatalog","_id":"P020"}}
{"product_id":"P020","name":"Electric Scooter","description":"Eco-friendly electric scooter with long battery life.","category":"Transportation","price":299.99,"stock_quantity":50,"supplier":"EcoRide","release_date":"2024-08-10","tags":["electric","scooter","transportation"],"rating":4.7}
### 运行结果
![运行结果](C:\迅雷下载\高级数据库\作业\实验二\图六.png)
![查看结果](C:\迅雷下载\高级数据库\作业\实验二\图七.png)
### 2.3 订单目录  
POST /_bulk?refresh
{"index":{"_index":"ordercatalog","_id":"OR001"}}
{"order_id":"OR001","customer_id":"C001","order_date":"2024-01-10","status":"completed","total_amount":150.75,"items":[{"product_id":"P001","quantity":2,"price":50.00},{"product_id":"P002","quantity":1,"price":50.75}],"shipping_address":"123 Main St, Anytown, USA","payment_method":"credit_card","shipping_date":"2024-01-11","delivery_date":"2024-01-15"}
{"index":{"_index":"ordercatalog","_id":"OR002"}}
{"order_id":"OR002","customer_id":"C002","order_date":"2024-01-15","status":"pending","total_amount":89.99,"items":[{"product_id":"P003","quantity":1,"price":89.99}],"shipping_address":"456 Elm St, Othertown, USA","payment_method":"paypal","shipping_date":"2024-01-16","delivery_date":"2024-01-20"}
{"index":{"_index":"ordercatalog","_id":"OR003"}}
{"order_id":"OR003","customer_id":"C003","order_date":"2024-01-20","status":"shipped","total_amount":120.50,"items":[{"product_id":"P004","quantity":3,"price":40.00}],"shipping_address":"789 Maple Ave, Sometown, USA","payment_method":"debit_card","shipping_date":"2024-01-21","delivery_date":"2024-01-25"}
{"index":{"_index":"ordercatalog","_id":"OR004"}}
{"order_id":"OR004","customer_id":"C004","order_date":"2024-01-25","status":"completed","total_amount":75.00,"items":[{"product_id":"P005","quantity":5,"price":15.00}],"shipping_address":"101 Oak St, Anycity, USA","payment_method":"credit_card","shipping_date":"2024-01-26","delivery_date":"2024-01-30"}
{"index":{"_index":"ordercatalog","_id":"OR005"}}
{"order_id":"OR005","customer_id":"C005","order_date":"2024-02-01","status":"cancelled","total_amount":200.00,"items":[{"product_id":"P006","quantity":2,"price":100.00}],"shipping_address":"202 Pine St, Otherville, USA","payment_method":"bank_transfer","shipping_date":"2024-02-02","delivery_date":"2024-02-06"}
{"index":{"_index":"ordercatalog","_id":"OR006"}}
{"order_id":"OR006","customer_id":"C006","order_date":"2024-02-05","status":"completed","total_amount":300.25,"items":[{"product_id":"P007","quantity":1,"price":300.25}],"shipping_address":"303 Cedar Rd, Newtown, USA","payment_method":"credit_card","shipping_date":"2024-02-06","delivery_date":"2024-02-10"}
{"index":{"_index":"ordercatalog","_id":"OR007"}}
{"order_id":"OR007","customer_id":"C007","order_date":"2024-02-10","status":"pending","total_amount":45.99,"items":[{"product_id":"P008","quantity":3,"price":15.33}],"shipping_address":"404 Birch Ln, Oldtown, USA","payment_method":"paypal","shipping_date":"2024-02-11","delivery_date":"2024-02-15"}
{"index":{"_index":"ordercatalog","_id":"OR008"}}
{"order_id":"OR008","customer_id":"C008","order_date":"2024-02-15","status":"shipped","total_amount":89.50,"items":[{"product_id":"P009","quantity":2,"price":44.75}],"shipping_address":"505 Spruce St, Littletown, USA","payment_method":"debit_card","shipping_date":"2024-02-16","delivery_date":"2024-02-20"}
{"index":{"_index":"ordercatalog","_id":"OR009"}}
{"order_id":"OR009","customer_id":"C009","order_date":"2024-02-20","status":"completed","total_amount":60.00,"items":[{"product_id":"P010","quantity":4,"price":15.00}],"shipping_address":"606 Willow Ave, Bigcity, USA","payment_method":"credit_card","shipping_date":"2024-02-21","delivery_date":"2024-02-25"}
{"index":{"_index":"ordercatalog","_id":"OR010"}}
{"order_id":"OR010","customer_id":"C010","order_date":"2024-02-25","status":"cancelled","total_amount":150.00,"items":[{"product_id":"P011","quantity":10,"price":15.00}],"shipping_address":"707 Poplar Dr, Smalltown, USA","payment_method":"bank_transfer","shipping_date":"2024-02-26","delivery_date":"2024-03-01"}
{"index":{"_index":"ordercatalog","_id":"OR011"}}
{"order_id":"OR011","customer_id":"C011","order_date":"2024-03-01","status":"completed","total_amount":110.00,"items":[{"product_id":"P012","quantity":2,"price":55.00}],"shipping_address":"808 Chestnut Blvd, Metropolis, USA","payment_method":"credit_card","shipping_date":"2024-03-02","delivery_date":"2024-03-06"}
{"index":{"_index":"ordercatalog","_id":"OR012"}}
{"order_id":"OR012","customer_id":"C012","order_date":"2024-03-05","status":"pending","total_amount":75.99,"items":[{"product_id":"P013","quantity":3,"price":25.33}],"shipping_address":"909 Ash Ct, Villagetown, USA","payment_method":"paypal","shipping_date":"2024-03-06","delivery_date":"2024-03-10"}
{"index":{"_index":"ordercatalog","_id":"OR013"}}
{"order_id":"OR013","customer_id":"C013","order_date":"2024-03-10","status":"shipped","total_amount":200.00,"items":[{"product_id":"P014","quantity":4,"price":50.00}],"shipping_address":"1010 Fir Ln, Hamlet, USA","payment_method":"debit_card","shipping_date":"2024-03-11","delivery_date":"2024-03-15"}
{"index":{"_index":"ordercatalog","_id":"OR014"}}
{"order_id":"OR014","customer_id":"C014","order_date":"2024-03-15","status":"completed","total_amount":90.00,"items":[{"product_id":"P015","quantity":6,"price":15.00}],"shipping_address":"1111 Cypress St, Township, USA","payment_method":"credit_card","shipping_date":"2024-03-16","delivery_date":"2024-03-20"}
{"index":{"_index":"ordercatalog","_id":"OR015"}}
{"order_id":"OR015","customer_id":"C015","order_date":"2024-03-20","status":"cancelled","total_amount":135.00,"items":[{"product_id":"P016","quantity":9,"price":15.00}],"shipping_address":"1212 Redwood Rd, Cityville, USA","payment_method":"bank_transfer","shipping_date":"2024-03-21","delivery_date":"2024-03-25"}
{"index":{"_index":"ordercatalog","_id":"OR016"}}
{"order_id":"OR016","customer_id":"C016","order_date":"2024-03-25","status":"completed","total_amount":250.00,"items":[{"product_id":"P017","quantity":5,"price":50.00}],"shipping_address":"1313 Cherry Ave, Urbantown, USA","payment_method":"credit_card","shipping_date":"2024-03-26","delivery_date":"2024-03-30"}
{"index":{"_index":"ordercatalog","_id":"OR017"}}
{"order_id":"OR017","customer_id":"C017","order_date":"2024-03-30","status":"pending","total_amount":60.00,"items":[{"product_id":"P018","quantity":2,"price":30.00}],"shipping_address":"1414 Beech St, Suburbia, USA","payment_method":"paypal","shipping_date":"2024-03-31","delivery_date":"2024-04-04"}
{"index":{"_index":"ordercatalog","_id":"OR018"}}
{"order_id":"OR018","customer_id":"C018","order_date":"2024-04-04","status":"shipped","total_amount":100.00,"items":[{"product_id":"P019","quantity":4,"price":25.00}],"shipping_address":"1515 Palm Dr, Downtown, USA","payment_method":"debit_card","shipping_date":"2024-04-05","delivery_date":"2024-04-09"}
{"index":{"_index":"ordercatalog","_id":"OR019"}}
{"order_id":"OR019","customer_id":"C019","order_date":"2024-04-09","status":"completed","total_amount":180.00,"items":[{"product_id":"P020","quantity":6,"price":30.00}],"shipping_address":"1616 Pine St, Uptown, USA","payment_method":"credit_card","shipping_date":"2024-04-10","delivery_date":"2024-04-14"}
{"index":{"_index":"ordercatalog","_id":"OR020"}}
{"order_id":"OR020","customer_id":"C020","order_date":"2024-04-14","status":"cancelled","total_amount":220.00,"items":[{"product_id":"P021","quantity":11,"price":20.00}],"shipping_address":"1717 Maple Ave, Seaside, USA","payment_method":"bank_transfer","shipping_date":"2024-04-15","delivery_date":"2024-04-19"}
### 运行情况
![运行结果](C:\迅雷下载\高级数据库\作业\实验二\图八.png)  
GET /ordercatalog  
{  
  "query": {  
    "match_all": {}  
  }  
}  
![查看结果](C:\迅雷下载\高级数据库\作业\实验二\图九.png)
## 3. 高级查询&DSL练习  
### 3.1 用户信息数据  
1. 查询所有女性用户的姓名和电子邮件。  
GET /userinformation/_search  
{  
    "query": {  
    "match": {  
      "gender": "female"  
    }  
    },  
    "_source": ["name", "email"]  
}  
运行结果  
![查看结果](C:\迅雷下载\高级数据库\作业\实验二\图1.1.png)
2. 查找最后登录日期在2024年9月1日之后的所有活跃用户。  
{  
    "query": {  
    "range": {  
      "last_login": {  
        "gte": "2024-09-01T00:00:00"  
      }  
    }  
    }  
}  
运行结果  
![查看结果](C:\迅雷下载\高级数据库\作业\实验二\图1.2.png)
3. 查询住在"Anytown"的用户。  
GET /userinformation/_search  
{  
    "query": {  
    "match": {  
      "city": "Anytown"  
    }  
    }  
}  
运行结果  
![查看结果](C:\迅雷下载\高级数据库\作业\实验二\图1.3.png)
4. 查找出生日期在1990年之后的所有用户。    
GET /userinformation/_search  
{  
    "query": {  
    "range": {  
      "date_of_birth": {  
        "gte": "1990-01-01"    
      }  
    }  
    }  
}   
运行结果
![查看结果](C:\迅雷下载\高级数据库\作业\实验二\图1.4.png)
5. 查询所有状态为"inactive"的用户。  
GET /userinformation/_search  
{  
    "query": {  
    "term": {  
      "status": "inactive"  
    }  
    }   
}  
运行结果
![查看结果](C:\迅雷下载\高级数据库\作业\实验二\图1.5.png)
6. 查找注册日期在2023年1月1日到2023年12月31日之间的用户。  
GET /userinformation/_search  
{  
    "query": {  
    "range": {  
      "registration_date": {  
        "gte": "2023-01-01",  
        "lte": "2023-12-31"  
      }  
    }  
    }  
}  
运行结果
![查看结果](C:\迅雷下载\高级数据库\作业\实验二\图1.6.png)
7. 查询名字为"Bob Smith"的用户的详细信息。  
GET /userinformation/_search  
{  
    "query": {  
    "match": {  
      "name": "Bob Smith"  
    }  
    }  
}  
运行结果
![查看结果](C:\迅雷下载\高级数据库\作业\实验二\图1.7.png)
8. 查找电话号码以"123"开头的用户。  
GET /userinformation/_search
{  
    "query": {  
    "prefix": {  
      "phone_number": "123"  
    }  
    }  
}  
运行结果
![查看结果](C:\迅雷下载\高级数据库\作业\实验二\图1.8.png)
9. 查询电子邮件域为"example.com"的所有用户。
 GET /userinformation/_search  
    {  
    "query": {  
    "wildcard": {  
      "email": "*example.com"  
    } 
    }  
    }   
    运行结果
    ![查看结果](C:\迅雷下载\高级数据库\作业\实验二\图1.9.png)
10. 查找所有名字中包含"Lee"的用户。  
GET /userinformation/_search  
{  
    "query": {  
    "match": {  
      "name": "*Lee*"  
    }  
    }  
}  
运行结果  
![查看结果](C:\迅雷下载\高级数据库\作业\实验二\图1.10.png)
### 3.2 产品目录数据  
1. 查询所有类别为"Audio"的产品名称和价格。  
GET /productcatalog/_search  
{  
    "query": {  
    "match": {  
      "category": "Audio"  
    }  
    },  
    "_source": ["name", "price"]  
}  
运行结果  
![查看结果](C:\迅雷下载\高级数据库\作业\实验二\图2.1.png)
2. 查找价格高于50美元的所有产品。  
GET /productcatalog/_search  
{  
    "query": {  
    "range": {  
      "price": {  
        "gt": 50  
      }  
    }  
    }  
}  
运行结果  
![查看结果](C:\迅雷下载\高级数据库\作业\实验二\图2.2.png)
3. 查询库存数量少于100的产品。 
GET /productcatalog/_search  
{  
    "query": {  
    "range": {  
      "stock_quantity": {  
        "lt": 100  
      }  
    }  
    }  
}   
运行结果  
![查看结果](C:\迅雷下载\高级数据库\作业\实验二\图2.3.png)
4. 查找评分高于4.5的所有产品。  
GET /productcatalog/_search  
{  
    "query": {  
    "range": {  
      "rating": {  
        "gt": 4.5  
      }  
    }  
    }  
}  
运行结果  
![查看结果](C:\迅雷下载\高级数据库\作业\实验二\图2.4.png)
5. 查询标签中包含"smart"的所有产品。  
GET /productcatalog/_search  
{  
    "query": {  
    "match": {
      "tags": "smart"  
    }  
    }  
}  
运行结果  
![查看结果](C:\迅雷下载\高级数据库\作业\实验二\图2.5.png)
6. 查找供应商为"TechCorp"的产品。  
GET /productcatalog/_search  
{  
    "query": {  
    "term": {  
      "supplier": {  
        "value": "TechCorp"  
      }  
    }  
    }  
}  
运行结果  
![查看结果](C:\迅雷下载\高级数据库\作业\实验二\图2.6.png)
7. 查询发布日期在2023年6月1日之后的所有产品。 
GET /productcatalog/_search  
{  
    "query": {  
    "range": {  
      "release_date": {  
        "gt": "2023-06-01"  
      }  
    }  
    }  
}   
运行结果  
![查看结果](C:\迅雷下载\高级数据库\作业\实验二\图2.7.png)
8. 查找描述中包含"wireless"的产品。  
GET /productcatalog/_search  
{  
    "query": {  
    "match": {  
      "description": "wireless"  
    }  
    }  
}  
运行结果  
![查看结果](C:\迅雷下载\高级数据库\作业\实验二\图2.8.png)
9. 查询价格在20美元到100美元之间的所有产品。  
GET /productcatalog/_search  
{  
    "query": {  
    "range": {  
      "price": {  
        "gte": 20,  
        "lte": 100  
      }  
    }  
    }  
}  
运行结果  
![查看结果](C:\迅雷下载\高级数据库\作业\实验二\图2.9.png)
10. 查找产品名称中包含"Light"的所有产品。 
GET /productcatalog/_search  
{  
    "query": {  
    "match": {  
      "name": "Light"  
    }  
    }  
}   
运行结果  
![查看结果](C:\迅雷下载\高级数据库\作业\实验二\图2.10.png)
### 3.3 订单记录数据  
GET /ordercatalog/_search  
{  
  "query": {  
    "term": {  
      "status": "completed"  
    }  
  },  
  "_source": ["order_id", "total_amount"]  
}  
1. 查询所有状态为"compleed"的订单的订单ID和总金额。  
  运行结果  
  ![查看结果](C:\迅雷下载\高级数据库\作业\实验二\图3.1.png)

2. 查找总金额大于100美元的所有订单。  
  GET /ordercatalog/_search  
  {  
    "query": {
   "range": {  
     "total_amount": {  
       "gt": 100  
     }  
   }  
    }  
  }  
  运行结果  
  ![查看结果](C:\迅雷下载\高级数据库\作业\实验二\图3.2.png)

3. 查询支付方式为"paypal"的订单。  
  GET /ordercatalog/_search  
  {  
    "query": {  
   "term": {  
     "payment_method": "paypal"  
   }  
    }  
  }    
  运行结果  
  ![查看结果](C:\迅雷下载\高级数据库\作业\实验二\图3.3.png)

4. 查找订单日期在2024年2月之后的所有订单。  

  GET /ordercatalog/_search
  {
    "query": {
      "range": {
        "order_date": {
          "gt": "2024-02-01"
        }
      }
    }
  }

  运行结果  
  ![查看结果](C:\迅雷下载\高级数据库\作业\实验二\图3.4.png)

5. 查询包含产品ID为"P001"的订单。  
  运行结果  

  GET /ordercatalog/_search
  {
    "query": {
      "bool": {
        "filter": {
          "term": {
            "items.product_id.keyword": "P001"
          }
        }
      }
    }
  }

6. ![查看结果](C:\迅雷下载\高级数据库\作业\实验二\图3.5.png)

7. 查找所有状态为"cancelled"的订单的客户ID。  

  GET /ordercatalog/_search
  {
    "query": {
      "term": {
        "status": "cancelled"
      }
    },
    "_source": ["customer_id"]
  }

  运行结果  
  ![查看结果](C:\迅雷下载\高级数据库\作业\实验二\图3.6.png)

8. 查询发货日期在2024年1月15日之前的订单。  

  GET /ordercatalog/_search
  {
    "query": {
      "range": {
        "shipping_date": {
          "lt": "2024-01-15"
        }
      }
    }
  }

  运行结果  
  ![查看结果](C:\迅雷下载\高级数据库\作业\实验二\图3.7.png)

9. 查找使用"credit_card"支付的订单。  

  GET /ordercatalog/_search
  {
    "query": {
      "term": {
        "payment_method": "credit_card"
      }
    }
  }

  运行结果  
  ![查看结果](C:\迅雷下载\高级数据库\作业\实验二\图3.8.png)

10. 查询总金额在50美元到200美元之间的所有订单。 

  GET /ordercatalog/_search
  {
    "query": {
      "range": {
        "total_amount": {
          "gte": 50,
          "lte": 200
        }
      }
    }
  }

  运行结果  
  ![查看结果](C:\迅雷下载\高级数据库\作业\实验二\图3.9.png) 

11. 查找订单ID中包含"OR01"的所有订单。  GET /ordercatalog/_search
    {
      "query": {
        "wildcard": {
          "order_id.keyword": "OR01*"
        }
      }
    }

    运行结果  
    ![查看结果](C:\迅雷下载\高级数据库\作业\实验二\图3.10.png)
![图1 1](https://github.com/user-attachments/assets/135e5709-8cbe-430e-b73d-c535b4e8f0e5)
![图1 2](https://github.com/user-attachments/assets/5e974dd2-d8b3-4e32-af3f-da46eeb3616e)
![图1 3](https://github.com/user-attachments/assets/01d0a3ac-1e59-4988-834d-7afec1d370ef)
![图1 4](https://github.com/user-attachments/assets/80883299-2b3f-4686-aae7-c64a35a601e9)
![图1 5](https://github.com/user-attachments/assets/0b33e79b-c130-4340-943c-cc45ed9cd300)
![图1 6](https://github.com/user-attachments/assets/721a83fa-4f74-4d84-803f-1db39bb7a585)
![图1 7](https://github.com/user-attachments/assets/a35e94f3-99e1-4c41-aa13-085e2d1f5568)
![图1 8](https://github.com/user-attachments/assets/d75c7087-581e-49cc-84c9-f6daf4e2b4b5)
![图1 9](https://github.com/user-attachments/assets/94a7a8f7-3654-44ad-b80b-77cea977c6e9)
![图1 10](https://github.com/user-attachments/assets/47987235-149e-4547-8eb0-329e5f3c01e9)
![图2 1](https://github.com/user-attachments/assets/abc95727-c2cf-45a2-909f-6a3841dc58ac)
![图2 2](https://github.com/user-attachments/assets/246d38c4-d453-4ad4-9670-c342595e68a4)
![图2 3](https://github.com/user-attachments/assets/5edb67d3-a71a-4130-8b31-c2d30f021ceb)
![图2 4](https://github.com/user-attachments/assets/f4c97d46-6205-4305-9638-f80dd1357843)
![图2 5](https://github.com/user-attachments/assets/e91d4e10-02d8-4d70-b2ae-dd80bd1a6543)
![图2 7](https://github.com/user-attachments/assets/5aa21175-bdf4-44c9-b152-f2ac869620e4)
![图2 8](https://github.com/user-attachments/assets/a22a2e6d-e431-4d9f-8a7b-33938a9e8264)
![图2 9](https://github.com/user-attachments/assets/f4b3b127-5794-4197-a780-01a2f363465e)
![图2 10](ht
![图五](https://github.com/user-attachments/assets/5de898e4-6586-4be7-8016-ea6fcf64d644)
![图一](https://github.com/user-attachments/assets/a7294d23-198b-4bec-b2af-1bb613009155)
tps://github.com/user-attachments/assets/55385f3d-c88f-456a-b117-0b94b72ff721)
![图3 1](https://github.com/user-attachments/assets/5392257f-831b-4c04-8f9e-c2129962c00e)
![图3 2](https://github.com/user-attachments/assets/377616b4-0378-4491-b9b6-99760026a847)
![图3 3](https://github.com/user-attachments/assets/d5360db6-fa41-47ef-8216-f1a9af5e7d78)
![图3 4](https://github.com/user-attachments/assets/6a3a9dfd-412d-4a12-ae1e-bdeced18f235)
![图3 5](https://github.com/user-attachments/assets/b3378f7b-3f07-4e1b-8b96-110e5d239836)
![图3 6](https://github.com/user-attachments/assets/bd6f2782-89d2-4bc9-9e42-0fdb1af2a540)
![图3 7](https://github.com/user-attachments/assets/218b56e4-15df-4616-827c-2e50818479fd)
![图3 8](https://github.com/user-attachments/assets/c9ce909e-d854-4f58-a9d2-4c02028da6e6)
![图3 9](https://github.com/user-attachments/assets/c8f2857e-b842-46dc-993f-e6bacc387456)
![图3 10](https://github.com/user-attachments/assets/c96c9d67-8576-481c-ab10-1154aa97baad)
![图9](https://github.com/user-attachments/assets/43e36e06-40df-4658-b8cc-73926c991e5f)
![图八](https://github.com/user-attachments/assets/2d66a56a-fb21-4785-937f-79093a52cfc5)
![图二](https://github.com/user-attachments/assets/d160d16d-8609-4e3b-9b93-050d6b2f64f5)
![图九](https://github.com/user-attachments/assets/87ba0e7d-9460-463b-b60b-4eee87563875)
![图六](https://github.com/user-attachments/assets/db11e6b9-e6e8-4aad-98a3-a74b1cd2e610)
![图七](https://github.com/user-attachments/assets/8be9afc9-ded3-484b-a191-8268fa8b79c9)
![图三](https://github.com/user-attachments/assets/ba06cc4c-8339-45d0-aae6-35d607f64c14)
![图十](https://github.com/user-attachments/assets/d7cb9b4b-aa51-4538-ab15-ec61a2c29aa5)
![图四](https://github.com/user-attachments/assets/0071f5f1-ad79-46c0-9214-043060e5a11b)
