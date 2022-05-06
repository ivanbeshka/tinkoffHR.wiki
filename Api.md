* # Employees
## call: `Firebase.firestore.collection("employees")`
## answer: `List<QueryDocumentSnapshot>`
### QueryDocumentSnapshot include: 
### id: String 
*     IWPiQDppRkcpJ3n2OUl8
### data: Map
*     achievement=Спикер `String`,
*     employment_date=Timestamp(seconds=1651777200, nanoseconds=0) `Timestamp`, 
*     birth_date=Timestamp(seconds=1651777200, nanoseconds=0) `Timestamp`, 
*     project=Tinkoff HR `String`, 
*     bio=Жизнь дана мне один раз. И я живу так, как я хочу! `String`, 
*     company_position=Разработчик `String`, 
*     table_num=1 `Integer`, 
*     photo_url=https://club.sov-teh.ru/upload/iblock/f89/f89730bd3b5d419349e5b44ca64d9182.jpg `String`, 
*     fio=Иванов Александр Александрович `String`, 
*     email=this_is_employee@gmail.com `String`, 
*     status=Работаю `String`


* # Products
## call: `Firebase.firestore.collection("products")`
## answer: `List<QueryDocumentSnapshot>`
### QueryDocumentSnapshot include: 
### id: String 
*     IWPiQDppRkcpJ3n2OUl8
### data: Map 
*     articul=123123 `Integer`,
*     category=Еда `String`, 
*     name=Кофе, 100гр `String`, 
*     photo_url=https://club.sov-teh.ru/upload/iblock/f89/f89730bd3b5d419349e5b44ca64d9182.jpg `String`


* # Product votes
## call: `Firebase.firestore.collection("product_votes")`
## answer: `List<QueryDocumentSnapshot>`
### QueryDocumentSnapshot include: 
### id: String 
*     IWPiQDppRkcpJ3n2OUl8
### data: Map 
*     order_id=IWPiQDppRkcpJ3n2OUl8 `String`,
*     product_id=IWPiQDppRkcpJ3n2OUl8 `String`, 
*     user_ids=List(IWPiQDppRkcpJ3n2OUl8, ... , IWPiQDppRkcpJ3n2OUl8, IWPiQDppRkcpJ3n2OUl8) `List<String>`


* # Product quantity in order
## call: `Firebase.firestore.collection("products_order")`
## answer: `List<QueryDocumentSnapshot>`
### QueryDocumentSnapshot include: 
### id: String 
*     IWPiQDppRkcpJ3n2OUl8
### data: Map 
*     order_id=IWPiQDppRkcpJ3n2OUl8 `String`,
*     product_id=IWPiQDppRkcpJ3n2OUl8 `String`, 
*     quantity=10 `Integer`


* # Orders
## call: `Firebase.firestore.collection("orders")`
## answer: `List<QueryDocumentSnapshot>`
### QueryDocumentSnapshot include: 
### id: String 
*     IWPiQDppRkcpJ3n2OUl8
### data: Map 
*     date=Timestamp(seconds=1651777200, nanoseconds=0) `Timestamp`,
*     store_name=Комус `String`, 
*     product_ids=List(IWPiQDppRkcpJ3n2OUl8, ... , IWPiQDppRkcpJ3n2OUl8, IWPiQDppRkcpJ3n2OUl8) `List<String>`, 


* # Cafes
## call: `Firebase.firestore.collection("cafes")`
## answer: `List<QueryDocumentSnapshot>`
### QueryDocumentSnapshot include: 
### id: String 
*     IWPiQDppRkcpJ3n2OUl8
### data: Map 
*     average_check=37.6 `Float`,
*     business_lunch=true `Boolean`, 
*     geolocation=Geopoint(latitude=1.3434324324, longitude=56.43234) `Geopoint`, 
*     name=Cafe name `String`


* # Cafe reviews
## call: `Firebase.firestore.collection("cafes")`
## answer: `List<QueryDocumentSnapshot>`
### QueryDocumentSnapshot include: 
### id: String 
*     IWPiQDppRkcpJ3n2OUl8
### data: Map 
*     cafe_id=IWPiQ8ppR6cp53n2OUl8 `String`,
*     minuses=всё оки `String`, 
*     pluses=не обнаружил `String`, 
*     raiting=7.92 `Float`,
*     user_id=IUOiQ8zpR6cp53n2OUl8 `String`


* # Faqs
## call: `Firebase.firestore.collection("faqs")`
## answer: `List<QueryDocumentSnapshot>`
### QueryDocumentSnapshot include: 
### id: String 
*     IWPiQDppRkcpJ3n2OUl8
### data: Map 
*     title=Скидки от партнеров `String`, 
*     content=Кодовое слово - Tinkoff \nсписок партнеров\n `String`