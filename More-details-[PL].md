# Więcej szczegółów

Modele order, product, supplier, shipper, customer oraz employee posiadają operacje **CRUD**. Aplikacja została postawiona na porcie **8080**, użytkownik może wykonywać następujące operacje.

### 1) Order
GET: http://localhost:8080/orders
Metoda ta zwraca wszystkie ordery znajdujące się w bazie danych.

GET by-ship-name : http://localhost:8080/orders/search?shipName=Mr. Alan
Metoda zwróci tylko ordery posiadające shipName “Mr. Alan”.

POST : http://localhost:8080/orders
Metoda tworzy nowe zamówienie, należy przesłać body, np:

	{
		"orderDate" : "1993-06-23",
		"requiredDate" : "1993-07-23",
		"shippedDate" : "1993-07-21",
		"freight" : 83,
		"shipName" : "Mr. Alan",
		"shipAddress" : "Rua do Paço",
		"shipCity" : "Rio de Janeiro",
		"shipRegion" : "RJ",
		"shipPostalCode" : "05454-876",
		"shipCountry" : "Brazil",
		"customerId": "5a61bf347606643de07aa311",
		"employeeId": "5a61bf347606643de07aa312",
		"shipperId": "5a61bf347606643de07aa313",
		"orderDetails": [
			{
					"productId": "5a61bf347606643de07aa321",
					"unitPrice": 5,
					"quantity": 1,
					"discount": 0.0
			},
			{
					"productId": "5a61bf347606643de07aa322",
					"unitPrice": 10,
					"quantity": 1,
					"discount": 0.0
			}
		]
	}


DELETE - http://localhost:8080/orders/EXAMPLE_ID
Pozwala na usunięcie order o konkretnym id.


### 2) Product
GET: http://localhost:8080/products
Metoda zwracająca wszystkie produkty znajdujące się na bazie.

POST: http://localhost:8080/products
Pozwala na dodanie nowego produktu do bazy danych. Przykładowe dodanie produktu:

	[
			{
				"name": "Chai",
				"quantityPerUnit": 1,
				"unitPrice": 1,
				"unitsInStock": 10,
				"unitsOnOrder": 0,
				"reorderLevel": 0,
				"discontinued": "false",
				"supplierId": "5a315ee12b128910500eb16a",
				"category": {
					"name": "Soft drinks",
					"description": "coffees, teas, beers, and ales",
					"picture": "0x151C2F00020000000D000E0014002100FFFFFFFF4269746D617020496D616765005061696E742E5069637475726500010500000200000007000000504272757368000000000000000000A0290000424D98290000000000005600000028000000AC00000078000000010004000000000000000000880B0000880B0000080000"
				}
			}
	]

DELETE - http://localhost:8080/products/EXAMPLE_ID
Pozwala na usunięcie productu o konkretnym id.

### 3) suppliers
GET - http://localhost:8080/suppliers
Metoda zwraca wszystkich supplierów znajdujących się na bazie

GET by-id - http://localhost:8080/suppliers/5a5504938707d0064c123a39
Zwróci tylko jednego suppliera o podanym id.

GET by-city http://localhost:8080/suppliers/search?city=London
Metoda zwraca supplierów z miasta Londyn.

POST - http://localhost:8080/suppliers
Pozwala na dodanie nowego suppliera.

	{
		"companyName" : "fairy",
		"contactName" : "fai",
		"contactTitle" : "mr",
		"address" : "Oslo",
		"city" : "Oslo",
		"region" : "Oslo",
		"postalCode" : "+44",
		"country" : "Norway",
		"phone" : "+44754853652",
		"fax" : "124521478"
	}

DELETE - http://localhost:8080/suppliers/EXAMPLE_ID
Pozwala na usunięcie suppliera o konkretnym id.

### 4) Shippers
GET - http://localhost:8080/shippers
Metoda zwraca wszystkich shipperów znajdujących się w bazie danych.

GET-BY-ID - http://localhost:8080/shippers/EXAMPLE_ID
Metoda zwraca shippera o podanym ID.

DELETE - http://localhost:8080/shippers/EXAMPLE_ID
Pozwala na usunięcie shippera o konkretnym id.

POST - http://localhost:8080/shippers
Pozwala na dodanie nowego shippera. Przykładowe dane:

    {
        "companyName" : "United Package",
        "phone" : "(503) 555-3199"
    }

### 5) Employees

GET - http://localhost:8080/employees
Metoda pobiera wszystkich employees z bazy danych.

GET-BY-ID - http://localhost:8080/employees/EXAMPLE_ID
Metoda umożliwia pobranie employee o konkretnym ID.

DELETE - http://localhost:8080/employees/EXAMPLE_ID
Metoda pozwala na usunięcie employee o konkretnym ID.

POST - http://localhost:8080/employees
Metoda umożliwia dodanie nowego employee.

	{
		"lastName" : "Fuller",
		"firstName" : "Andrew",
		"title" : "Sales Vice President",
		"titleOfCourtesy" : "Dr.",
		"birthDate" : "1952-02-19",
		"hireDate" : "1992-08-14",
		"address" : "908 W. Capital Way",
		"city" : "Tacoma",
		"region" : "WA",
		"postalCode" : "98401",
		"country" : "USA",
		"homePhone" : "(206) 555-9482",
		"extension" : 3457,
		"photo" : "0x01",
		"notes" : "Andrew received his BTS commercial in 1974 and a Ph.D. in international marketing from the University of Dallas in 1981.  He is fluent in French and Italian and reads German.  He joined the company as a sales representative was promoted to sales manager",
		"photoPath" : "http://accweb/emmployees/fuller.bmp"
	}

### 6) CUSTOMERS
GET - http://localhost:8080/customers
Pozwala na pobranie wszystkich customerów znajdujących się w bazie.

GET-BY-ID - http://localhost:8080/customers/EXAMPLE_ID
Pozwala na pobranie customera o określonym w URL ID.

DELETE - http://localhost:8080/customers/EXAMPLE_ID
Pozwala na usunięcie customera o konkretnym ID.

POST - http://localhost:8080/customers
Umożliwia dodanie customera do bazy danych.

	{
		"companyName" : "fairy",
		"contactName" : "fai",
		"contactTitle" : "mr",
		"address" : "Oslo",
		"city" : "Oslo",
		"region" : "Oslo",
		"postalCode" : "+44",
		"country" : "Norway",
		"phone" : "+44754853652",
		"fax" : "124521478"
	}

Udostępniony jest również endpoint REPORT, który pozwala użytkownikowi na pobranie zamówień w określonych datach:
http://localhost:8080/report?orderDateFrom=1991-02-01&orderDateTo=1992-06-07
Przykładowy wynik wygenerowanego raportu to:

	{
		"createTime": "2018-01-20T10:17:59.600407",
		"orderDateFrom": "1991-02-01",
		"orderDateTo": "1992-06-07",
		"totalOrders": 3,
		"orders": [
			{
				"id": "5a61c9d17606641b94b2f904",
				"orderDate": "1991-06-23",
				"requiredDate": "1993-07-23",
				"shippedDate": "1993-07-21",
				"freight": 83,
				"shipName": "Hanari Carnes",
				"shipAddress": "Rua do Paço",
				"shipCity": "Rio de Janeiro",
				"shipRegion": "RJ",
				"shipPostalCode": "05454-876",
				"shipCountry": "Brazil",
				"customer": {
					"id": "5a5f7cb17606642e39368c11",
					"companyName": "Janusz",
					"contactName": "jan",
					"contactTitle": "janek",
					"address": "Warsaw",
					"city": "Warsaw",
					"region": "Warsaw",
					"postalCode": "+48",
					"country": "Poland",
					"phone": "+48669584122",
					"fax": "146798451"
				},
				"employee": {
					"id": "5a22bf347606643de07aa312",
					"lastName": "Fuller",
					"firstName": "Andrew",
					"title": "Sales Vice President",
					"titleOfCourtesy": "Dr.",
					"birthDate": "1952-02-19",
					"hireDate": "1992-08-15",
					"address": "908 W. Capital Way",
					"city": "Tacoma",
					"region": "WA",
					"postalCode": "98401",
					"country": "USA",
					"homePhone": "(206) 555-9482",
					"extension": "3457",
					"photo": "AQ==",
					"notes": "Andrew received his BTS commercial in 1974 and a Ph.D. in international marketing from the University of Dallas in 1981.  He is fluent in French and Italian and reads German.  He joined the company as a sales representative was promoted to sales manager",
					"reportsTo": null,
					"photoPath": "http://accweb/emmployees/fuller.bmp"
				},
				"shipper": {
					"id": "3a61bf347606643de07aa221",
					"companyName": "Speedy Express",
					"phone": "(503) 555-9831"
				},
				"orderDetails": [
					{
						"product": {
							"id": "5a61bf347606643de07aa321",
							"productName": "Chai",
							"quantityPerUnit": "10 boxes x 20 bags",
							"unitPrice": 18,
							"unitsInStock": 39,
							"unitsOnOrder": 0,
							"reorderLevel": 10,
							"discontinued": false,
							"supplier": {
								"id": "5a2224938707d0064c123a31",
								"companyName": "Exotic Liquids",
								"contactName": "Charlotte Cooper",
								"contactTitle": "Purchasing Manager",
								"address": "49 Gilbert St.",
								"city": "London",
								"region": "NULL",
								"postalCode": "EC1 4SD",
								"country": "UK",
								"phone": "(171) 555-2222",
								"fax": "NULL",
								"homePage": "NULL"
							},
							"category": {
								"name": "Beverages",
								"description": "Soft drinks, coffees, teas, beers, and ales",
								"picture": "AQ=="
							}
						},
						"unitPrice": 5,
						"quantity": 1,
						"discount": 0
					},
					{
						"product": {
							"id": "5a61bf347606643de07aa322",
							"productName": "Chang",
							"quantityPerUnit": "24 - 12 oz bottles",
							"unitPrice": 19,
							"unitsInStock": 17,
							"unitsOnOrder": 40,
							"reorderLevel": 25,
							"discontinued": false,
							"supplier": {
								"id": "5a2224938707d0064c123a32",
								"companyName": "Grandma Kelly's Homestead",
								"contactName": "Regina Murphy",
								"contactTitle": "Sales Representative",
								"address": "707 Oxford Rd.",
								"city": "Ann Arbor",
								"region": "MI",
								"postalCode": "48104",
								"country": "USA",
								"phone": "(313) 555-5735",
								"fax": "(313) 555-3349",
								"homePage": "NULL"
							},
							"category": {
								"name": "Condiments",
								"description": "Sweet and savory sauces, relishes, spreads, and seasonings",
								"picture": "AQ=="
							}
						},
						"unitPrice": 10,
						"quantity": 1,
						"discount": 0
					}
				]
			},
			{
				"id": "5a61ca337606641b94b2f905",
				"orderDate": "1991-06-23",
				"requiredDate": "1993-07-23",
				"shippedDate": "1993-07-21",
				"freight": 83,
				"shipName": "Mr. Alan",
				"shipAddress": "Rua do Paço",
				"shipCity": "Rio de Janeiro",
				"shipRegion": "RJ",
				"shipPostalCode": "05454-876",
				"shipCountry": "Brazil",
				"customer": {
					"id": "5a5f7cb17606642e39368c11",
					"companyName": "Janusz",
					"contactName": "jan",
					"contactTitle": "janek",
					"address": "Warsaw",
					"city": "Warsaw",
					"region": "Warsaw",
					"postalCode": "+48",
					"country": "Poland",
					"phone": "+48669584122",
					"fax": "146798451"
				},
				"employee": {
					"id": "5a22bf347606643de07aa313",
					"lastName": "Leverling",
					"firstName": "Janet",
					"title": "Sales Representative",
					"titleOfCourtesy": "Ms.",
					"birthDate": "1963-08-31",
					"hireDate": "1992-04-02",
					"address": "722 Moss Bay Blvd.",
					"city": "Kirkland",
					"region": "WA",
					"postalCode": "98033",
					"country": "USA",
					"homePhone": "(206) 555-3412",
					"extension": "3355",
					"photo": "AQ==",
					"notes": "Janet has a BS degree in chemistry from Boston College (1984).  She has also completed a certificate program in food retailing management.  Janet was hired as a sales associate in 1991 and promoted to sales representative in February 1992.",
					"reportsTo": 2,
					"photoPath": "http://accweb/emmployees/leverling.bmp"
				},
				"shipper": {
					"id": "3a61bf347606643de07aa222",
					"companyName": "United Package",
					"phone": "(503) 555-3199"
				},
				"orderDetails": [
					{
						"product": {
							"id": "5a61bf347606643de07aa321",
							"productName": "Chai",
							"quantityPerUnit": "10 boxes x 20 bags",
							"unitPrice": 18,
							"unitsInStock": 39,
							"unitsOnOrder": 0,
							"reorderLevel": 10,
							"discontinued": false,
							"supplier": {
								"id": "5a2224938707d0064c123a31",
								"companyName": "Exotic Liquids",
								"contactName": "Charlotte Cooper",
								"contactTitle": "Purchasing Manager",
								"address": "49 Gilbert St.",
								"city": "London",
								"region": "NULL",
								"postalCode": "EC1 4SD",
								"country": "UK",
								"phone": "(171) 555-2222",
								"fax": "NULL",
								"homePage": "NULL"
							},
							"category": {
								"name": "Beverages",
								"description": "Soft drinks, coffees, teas, beers, and ales",
								"picture": "AQ=="
							}
						},
						"unitPrice": 5,
						"quantity": 1,
						"discount": 0
					},
					{
						"product": {
							"id": "5a61bf347606643de07aa322",
							"productName": "Chang",
							"quantityPerUnit": "24 - 12 oz bottles",
							"unitPrice": 19,
							"unitsInStock": 17,
							"unitsOnOrder": 40,
							"reorderLevel": 25,
							"discontinued": false,
							"supplier": {
								"id": "5a2224938707d0064c123a32",
								"companyName": "Grandma Kelly's Homestead",
								"contactName": "Regina Murphy",
								"contactTitle": "Sales Representative",
								"address": "707 Oxford Rd.",
								"city": "Ann Arbor",
								"region": "MI",
								"postalCode": "48104",
								"country": "USA",
								"phone": "(313) 555-5735",
								"fax": "(313) 555-3349",
								"homePage": "NULL"
							},
							"category": {
								"name": "Condiments",
								"description": "Sweet and savory sauces, relishes, spreads, and seasonings",
								"picture": "AQ=="
							}
						},
						"unitPrice": 10,
						"quantity": 1,
						"discount": 0
					}
				]
			},
			{
				"id": "5a61ca337606641b94b2f906",
				"orderDate": "1992-04-23",
				"requiredDate": "1993-07-23",
				"shippedDate": "1993-07-21",
				"freight": 103,
				"shipName": "Sydney",
				"shipAddress": "Sydney",
				"shipCity": "Sydney",
				"shipRegion": "RJ",
				"shipPostalCode": "05454-876",
				"shipCountry": "Aystrakua",
				"customer": {
					"id": "5a5f7cb17606642e39368c11",
					"companyName": "Janusz",
					"contactName": "jan",
					"contactTitle": "janek",
					"address": "Warsaw",
					"city": "Warsaw",
					"region": "Warsaw",
					"postalCode": "+48",
					"country": "Poland",
					"phone": "+48669584122",
					"fax": "146798451"
				},
				"employee": {
					"id": "5a22bf347606643de07aa312",
					"lastName": "Fuller",
					"firstName": "Andrew",
					"title": "Sales Vice President",
					"titleOfCourtesy": "Dr.",
					"birthDate": "1952-02-19",
					"hireDate": "1992-08-15",
					"address": "908 W. Capital Way",
					"city": "Tacoma",
					"region": "WA",
					"postalCode": "98401",
					"country": "USA",
					"homePhone": "(206) 555-9482",
					"extension": "3457",
					"photo": "AQ==",
					"notes": "Andrew received his BTS commercial in 1974 and a Ph.D. in international marketing from the University of Dallas in 1981.  He is fluent in French and Italian and reads German.  He joined the company as a sales representative was promoted to sales manager",
					"reportsTo": null,
					"photoPath": "http://accweb/emmployees/fuller.bmp"
				},
				"shipper": {
					"id": "3a61bf347606643de07aa222",
					"companyName": "United Package",
					"phone": "(503) 555-3199"
				},
				"orderDetails": [
					{
						"product": {
							"id": "5a61bf347a36643de07aa322",
							"productName": "Apple juice",
							"quantityPerUnit": "24 - 12 oz bottles",
							"unitPrice": 3.5,
							"unitsInStock": 45,
							"unitsOnOrder": 30,
							"reorderLevel": 21,
							"discontinued": false,
							"supplier": {
								"id": "5a2224938707d0064c123a32",
								"companyName": "Grandma Kelly's Homestead",
								"contactName": "Regina Murphy",
								"contactTitle": "Sales Representative",
								"address": "707 Oxford Rd.",
								"city": "Ann Arbor",
								"region": "MI",
								"postalCode": "48104",
								"country": "USA",
								"phone": "(313) 555-5735",
								"fax": "(313) 555-3349",
								"homePage": "NULL"
							},
							"category": {
								"name": "Drinks",
								"description": "Drinks",
								"picture": "AQ=="
							}
						},
						"unitPrice": 3.5,
						"quantity": 5,
						"discount": 0
					},
					{
						"product": {
							"id": "5a61bf347606643de07aa322",
							"productName": "Chang",
							"quantityPerUnit": "24 - 12 oz bottles",
							"unitPrice": 19,
							"unitsInStock": 17,
							"unitsOnOrder": 40,
							"reorderLevel": 25,
							"discontinued": false,
							"supplier": {
								"id": "5a2224938707d0064c123a32",
								"companyName": "Grandma Kelly's Homestead",
								"contactName": "Regina Murphy",
								"contactTitle": "Sales Representative",
								"address": "707 Oxford Rd.",
								"city": "Ann Arbor",
								"region": "MI",
								"postalCode": "48104",
								"country": "USA",
								"phone": "(313) 555-5735",
								"fax": "(313) 555-3349",
								"homePage": "NULL"
							},
							"category": {
								"name": "Condiments",
								"description": "Sweet and savory sauces, relishes, spreads, and seasonings",
								"picture": "AQ=="
							}
						},
						"unitPrice": 5,
						"quantity": 3,
						"discount": 0
					}
				]
			}
		]
	}


## Mapowanie
Aby w pełni wykorzystać funkcję mapowania obiektów w ramach obsługi Spring Data / MongoDB, należy zmapować obiekty za pomocą adnotacji @Document. Mimo że struktura mapowania nie musi mieć tej adnotacji (zbiory POJO będą poprawnie odwzorowane również bez adnotacji), pozwala to jednak skanerowi klasy znaleźć i wstępnie przetworzyć obiekty domeny, żeby wyodrębnić niezbędne  metadane.
@Id- zastosowane na poziomie pola do oznaczenia pola używanego do celów identyfikacji.
@Document - zastosowane na poziomie klasy, aby wskazać, że ta klasa kandyduje do mapowania do bazy danych.Można podać nazwę kolekcji, w której będzie przechowywana baza danych . Jest to odpowiednik @Entity w wersji Spring Data dla relacyjnych baz danych.

Aplikacja jest oparta o Javę 1.9 i Spring Boot 2.0 (Spring 5). Przyjemnym dodatkiem jest także framework WebFlux, który udostępnił programowanie w paradygmatach Reactive oraz Non-Blocking.
Reaktywne programowanie – jego filozofia opiera się na zdarzeniach. Komponenty naszej aplikacji powinny odpowiednio „reagować” – na interakcję z użytkownikiem, odpowiedź serwera czy błędy. Pozwala nam to również na osiągnięcie luźnych powiązań pomiędzy fragmentami aplikacji dzięki wymianie danych przy pomocy równoległych strumieni.
Programowanie nieblokokujące – oznacza to, że awaria lub zawieszenie wątku nie powoduje awarii lub zawieszenia innego wątku. Dotyczy aplikacji sterowanych asynchronicznie zdarzeniami, które wymagają niewielkiej liczby wątków do skalowania w pionie (tj. W ramach JVM), a nie w poziomie (tj. Poprzez tworzenie klastrów).
WebFlux – jest to moduł, który zawiera obsługę reaktywnych klientów HTTP I WebSocket oraz reaktywnych aplikacji sieciowych serwera ( w tym REST), przeglądarkę HTML.
Po stronie serwera WebFlux obsługuje 2 różne modele programowania:
•	Adnotacja oparta na @Controlleri inne adnotacje, które są obsługiwane również przez Spring MVC
•	Funkcjonalny routing oraz obsługa w stylu lambda 8
My skorzystaliśmy z drugiego podejścia. Oba modele wykonywane są na tym samym reaktywnym fundamencie dostosowywując nieblokujące środowiska wykonawcze HTTP do interfejsu API Reactive Streams. 
Kod jest zorganizowany w domenach: orders, products, reports, a serwisy odseparowane przy użyciu wzorca CQRS . Jego podstawą jest oddzielenie zapisu od odczytu. W tym celu zrealizowaliśmy dla każdego modelu dwa serwisy, które dzielą się metodami typu CRUD. Jeden z serwisów zajmuje się pobieraniem danych z bazy, a drugi dodawaniem rekordu, edycją oraz usuwaniem po konkretnym ID.
Zdecydowaliśmy się na skorzystanie z reaktywnych repozytoriów Spring Data Mongo. Składają się one  z zestawu metod CRUD zdefiniowanych w interfejsie Spring Data i metodach zapytań specyficznych dla domeny.
Przykładowe metody:

	public interface ReactiveMongoOperations {
	  /**
	   * Map the results of an ad-hoc query on the specified collection to a
	   * single instance of an object of the specified type.
	   */
	  <T> Mono<T> findOne(Query query, Class<T> entityClass);
	  /**
	   * Map the results of an ad-hoc query on the collection for the entity
	   * class to a List of the specified type.
	   */
	  <T> Flux<T> find(Query query, Class<T> entityClass);
	  /**
	   * Insert the object into the specified collection.
	   */
	  <T> Mono<T> insert(T objectToSave, String collectionName);
	  /**
	   * Insert the object into the collection for the entity type of the object
	   * to save.
	   */
	  <T> Mono<T> insert(Mono<? extends T> objectToSave);
	}

Niektóre metody np. InsertAll(..) - akceptują reaktywne typy do asynchronicznego przesyłania danych, które przychodzą do bazy danych MongoDB, np. Pochodzące z Flux kontrolera Spring Web Reactive, mapuje on asynchronicznie tablicę JSON przez Jacksona. Repozytoria pozwalają na opisanie obsługi żądań w reaktywny, nieblokujący sposób. Podstawową różnicą między zwykłymi repozytoriami MongoDB, a reaktywnymi jest to, że zamiast zwracać dokument lub listę dokumentów, zwracamy teraz obiekty Mono<T> (jest strumieniem elementów 0..1) dla pojedynczego dokumentu oraz Flux<T> (jest to strumień, który może emitować 0..n elementów.) dla wielu dokumentów.
Przechodząc do bardziej szczegółowej implementacji, każda z naszych domen posiada handlerFunction, zgodnie z zasadami funkcjonalnego programowania z użyciem WebFlux.
Przychodzące żądania HTTP są obsługiwane przez handlery, które są niejako funkcjami pobierającymi ServerRequest, a zwracającymi Mono<ServerResponse>. Jest to odpowiednik metody @RequestMapping. ServerRequest I ServerResponse to niezmienne interfejsy oferujące dostęp do podstawowych wiadomości HTTP. Obydwa są reaktywne, budują one na szczycie reaktora: żądanie ujawnia ciało jako Mono lub Flux (obydwa wykorzystywane są w naszym projekcie), odpowiedź akceptuje dowolne strumienia reaktywne.
**RouterFunctions **– kierowane są do nich prośby przychodzące. Są to funkcje pobierające server request, a zwracające Mono<HandlerFunction>.  Jeśli żądanie pasuje do konkretnej trasy, zwracana jest funkcja obsługi; w przeciwnym razie zwraca pustą Mono.
Rest Api udostępnia podstawowe operacje CRUD, oraz kilka dodatkowych jak przeszukiwania po konkretnych polach, czy generowanie szczegółowego raportu zamówień.

***


### 1) Model order:

	orderDate : data zamówienia
	requiredDate : kiedy powinno zostać dostarczone zamówienie
	shippedDate : data dostarczenia zamówienia
	Freight - cena dostawy
	Shipname - nazwa adresu dostawy
	Shipaddress - adres dostawy
	customerId: ID customera
	employeeID: ID employee
	Shipaddress - adres dostawy
	Shipcity - miasto dostawy
	Shipregion – województwo dostawy
	Shippostalcode - kod pocztowy
	Shipcountry - państwo
	orderDetails: {
	ProductId – ID produktu
	Unitprice - cena za produkt
	Quantity - liczba zamówionych produktów
	Discount - zniżka za produkt, podawana w [%]

### 2) Model product: 

	name - nazwa produktu
	Category - kategoria produktu
	Quantityperunit - ilość produktu
	Unitprice - cena produktu
	Unitsinstock - liczba jednostek produktu w magazynie
	Unitsinorder - liczba zamówionych produktów
	Reorderlevel - minimalna ilość produktu w zamówieniu

### 3) Model supplier:

    companyName : nazwa firmy
    contactName : nazwa kontaktu
    contactTitle : tytuł kontaktu
    address : adres dostawcy
    city : miasto dostawcy
    region : województwo dostawcy
    postalCode : kod pocztowy dostawcy
    country : kraj dostawcy
    phone : telefon dostawcy
    fax : fax dostawcy
    homePage : strona internetowa dostawcy

### 4) Model shipper:
	companyName: nazwa przewoźnika
	phone: numer telefonu przewoźnika

### 5) Model employee:

    lastName : nazwisko
    firstName : imię
    title : stanowisko
    titleOfCourtesy : tytuł
    birthDate : data urodzenia
    hireDate data zatrudnienia
    address : adres zamieszkania
    city : miasto
    region : województwo
    postalCode : kod pocztowy
    country : kraj
    homePhone : numer telefonu
    photo : zdjęcie
    notes : notatka
    photoPath : ścieżka, w której znajduje się zdjęcie


### 6) Model customer

    companyName : nazwa firmy
    contactName : nazwa kontaktu
    contactTitle : tytuł
    address : adres
    city : miasto
    region : województwo
    postalCode : kod pocztowy
    country : kraj
    phone : numer telefonu
    fax : numer faxu

### 7) Model category

    name: nazwa kategorii
    description : opis kategorii
    picture: obrazek dotyczący kategorii
