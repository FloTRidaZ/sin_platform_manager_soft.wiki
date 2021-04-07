# Почему Microsoft SQL Server
1. Легконастраиваема СУБД. Довольно легко настроить сервер для общего доступа и разрешить экземпляру использовать файловые потоки;
2. Файловые таблицы. Удобный инструмент для хранения файлов на сервере;
3. Особенности Transact-SQL. Главной особенностью Transact-SQL является возможность создания переменных во время запроса;
4. Интегрируемость. Легко интегрировать в проекты, разрабатывающиеся на популярных ЯП: C++, C#, Java;
5. Кроссплатформенность;
6. Наличие информативной документации по настройке и использованию СУБД на официальном форуме Microsoft.

# Проектирование запроса на создание таблиц в БД

USE sin_platform_db

CREATE TABLE picture_resource AS FILETABLE WITH(

	filetable_directory = 'picture'
	
);

CREATE TABLE audio_resource AS FILETABLE WITH(

	filetable_directory = 'audio'
	
);

CREATE TABLE description_resource AS FILETABLE WITH(

	filetable_directory = 'description'
	
);

CREATE TABLE product_type(

	id int identity(0, 1) NOT NULL,
	
	name nvarchar(max) NOT NULL,
	
	CONSTRAINT product_type_pk PRIMARY KEY(id)
	
);

INSERT INTO product_type(name) VALUES ('Other');

CREATE TABLE product (

	id uniqueidentifier DEFAULT newsequentialid() NOT NULL,
	
	name nvarchar(max) NOT NULL,
	
	price int NULL,
	
	count int NULL,
	
	description hierarchyid UNIQUE NOT NULL,
	
	CONSTRAINT product_price_ck CHECK(price > 0),
	
	CONSTRAINT product_pk PRIMARY KEY(id),
	
	CONSTRAINT product_description_fk FOREIGN KEY(description) REFERENCES description_resource(path_locator),
	
	CONSTRAINT product_count_ck CHECK(count > 0)
	
);

CREATE TABLE product_enum (

	product uniqueidentifier NOT NULL,
	
	type int NOT NULL,
	
	CONSTRAINT product_enum_type_fk FOREIGN KEY(type) REFERENCES product_type(id),
	
	CONSTRAINT product_enum_product_fk FOREIGN KEY(product) REFERENCES product(id),
	
	CONSTRAINT product_enum_pk PRIMARY KEY(product, type)
	
);

CREATE TABLE product_picture(

	product uniqueidentifier NOT NULL,
	
	picture hierarchyid NOT NULL,
	
	CONSTRAINT product_picture_product_fk FOREIGN KEY(product) REFERENCES product(id),
	
	CONSTRAINT product_picture_picture_fk FOREIGN KEY(picture) REFERENCES picture_resource(path_locator),
	
	CONSTRAINT product_picture_pk PRIMARY KEY(picture)
	
);

CREATE TABLE artist(

	id uniqueidentifier DEFAULT newsequentialid() NOT NULL,
	
	name nvarchar(max) NOT NULL,
	
	description hierarchyid UNIQUE NULL,
	
	picture hierarchyid UNIQUE NULL,
	
	CONSTRAINT artist_pk PRIMARY KEY(id),
	
	CONSTRAINT artist_description_fk FOREIGN KEY(description) REFERENCES description_resource(path_locator) ON DELETE SET NULL,
	
	CONSTRAINT artist_picture_fk FOREIGN KEY(picture) REFERENCES picture_resource(path_locator) ON DELETE SET NULL
	
);

CREATE TABLE album(

	id uniqueidentifier DEFAULT newsequentialid() NOT NULL,
	
	name nvarchar(max) NOT NULL,
	
	artist uniqueidentifier NOT NULL,
	
	description hierarchyid UNIQUE NULL,
	
	picture hierarchyid UNIQUE NULL,
	
	produce_date date NOT NULL DEFAULT(CAST(GETDATE() AS date)),
	
	CONSTRAINT album_pk PRIMARY KEY(id),
	
	CONSTRAINT album_description_fk FOREIGN KEY(description) REFERENCES description_resource(path_locator) ON DELETE SET NULL,
	
	CONSTRAINT album_picture_fk FOREIGN KEY(picture) REFERENCES picture_resource(path_locator) ON DELETE SET NULL,
	
	CONSTRAINT album_artist_fk FOREIGN KEY(artist) REFERENCES artist(id)
	
);

CREATE TABLE song(

	id uniqueidentifier DEFAULT newsequentialid() NOT NULL,
	
	name nvarchar(max) NOT NULL,
	
	album uniqueidentifier NOT NULL,
	
	src hierarchyid UNIQUE NOT NULL
	
	CONSTRAINT song_album_fk FOREIGN KEY(album) REFERENCES album(id),
	
	CONSTRAINT song_src_fk FOREIGN KEY(src) REFERENCES audio_resource(path_locator),
	
	CONSTRAINT song_pk PRIMARY KEY(id)
	
);

CREATE TABLE album_product(

	album uniqueidentifier NOT NULL UNIQUE,
	
	product uniqueidentifier NOT NULL,
	
	CONSTRAINT album_product_album_fk FOREIGN KEY(album) REFERENCES album(id),
	
	CONSTRAINT album_product_product_fk FOREIGN KEY(product) REFERENCES product(id),
	
	CONSTRAINT album_product_pk PRIMARY KEY(product)
	
);

CREATE TABLE users(

	telephone nvarchar(30) NOT NULL,
	
	email nvarchar(255) UNIQUE NOT NULL,
	
	password nvarchar(max) NOT NULL,
	
	name nvarchar(max) NOT NULL,
	
	surname nvarchar(max) NOT NULL,
	
	middle_name nvarchar(max) NOT NULL,
	
	CONSTRAINT users_pk PRIMARY KEY(telephone)
	
);

CREATE TABLE region(

	id uniqueidentifier DEFAULT newsequentialid() NOT NULL,
	
	name nvarchar(max),
	
	CONSTRAINT region_pk PRIMARY KEY(id)
	
);

INSERT INTO region(name) VALUES('Default')

CREATE TABLE predication(

	id uniqueidentifier DEFAULT newsequentialid() NOT NULL,

	region uniqueidentifier NOT NULL,

	term int NOT NULL,

	CONSTRAINT predication_pk PRIMARY KEY(id),

	CONSTRAINT predication_region_fk FOREIGN KEY(region) REFERENCES region(id)

);

CREATE TABLE delivery_price(

	id uniqueidentifier DEFAULT newsequentialid() NOT NULL,
	
	region uniqueidentifier NOT NULL,
	
	value int NOT NULL,
	
	CONSTRAINT delivery_price_region_fk FOREIGN KEY(region) REFERENCES region(id),
	
	CONSTRAINT delivery_price_pk PRIMARY KEY(id),
	
	CONSTRAINT delivery_price_value_ck CHECK(value > 0)
	
);

CREATE TABLE mail_service(

	id uniqueidentifier DEFAULT newsequentialid() NOT NULL,
	
	name nvarchar(max) NOT NULL,
	
	CONSTRAINT mail_service_pk PRIMARY KEY(id)
	
);

CREATE TABLE mail_predication(

	mail uniqueidentifier NOT NULL,
	
	predication uniqueidentifier NOT NULL,
	
	CONSTRAINT mail_predication_mail_fk FOREIGN KEY(mail) REFERENCES mail_service(id),
	
	CONSTRAINT mail_predication_predication_fk FOREIGN KEY(predication) REFERENCES predication(id),
	
	CONSTRAINT mail_predication_pk PRIMARY KEY(mail, predication)
	
);

CREATE TABLE mail_delivery_price(

	mail uniqueidentifier NOT NULL,
	
	delivery_price uniqueidentifier NOT NULL,
	
	CONSTRAINT mail_delivery_price_mail_fk FOREIGN KEY(mail) REFERENCES mail_service(id),
	
	CONSTRAINT mail_delivery_price_delivery_price_fk FOREIGN KEY(delivery_price) REFERENCES delivery_price(id),
	
	CONSTRAINT mail_delivery_price_pk PRIMARY KEY(mail, delivery_price)
	
);

CREATE TABLE order_status(

	id int identity(0, 1) NOT NULL,
	
	value nvarchar(max),
	
	CONSTRAINT order_status_pk PRIMARY KEY(id)
	
);

INSERT INTO order_status(value) VALUES('Выполнен'), ('Отменен'), ('Обрабатывается'), ('Отправлен')

CREATE TABLE orders(

	id uniqueidentifier DEFAULT newsequentialid(),
	
	user_id nvarchar(30) NOT NULL,
	
	product uniqueidentifier NOT NULL,
	
	mail_service uniqueidentifier NOT NULL,
	
	price int NOT NULL,
	
	count int NOT NULL,
	
	adress_destination nvarchar(max) NOT NULL,
	
	status int NOT NULL DEFAULT 2,
	
	region uniqueidentifier NOT NULL,
	
	creating_date date NOT NULL DEFAULT CAST(GETDATE() AS date),
	
	CONSTRAINT orders_region_fk FOREIGN KEY(region) REFERENCES region(id),
	
	CONSTRAINT orders_pk PRIMARY KEY(id),
	
	CONSTRAINT orders_user_id_fk FOREIGN KEY(user_id) REFERENCES users(telephone),
	
	CONSTRAINT orders_status_fk FOREIGN KEY(status) REFERENCES order_status(id),
	
	CONSTRAINT orders_product_fk FOREIGN KEY(product) REFERENCES product(id),
	
	CONSTRAINT orders_mail_service_fk FOREIGN KEY(mail_service) REFERENCES mail_service(id),
	
	CONSTRAINT orders_price_ck CHECK(price > 0),
	
	CONSTRAINT orders_count_ck CHECK(count > 0)
	
);

# Реляционная модель БД

## Файловые таблицы (audio_resource, description_resource, picture_resource)
1. path_locator: тип данных - hierarchyid, ключевое поле;
2. file_stream: тип данных - varbinary(max).

## product
![](https://sun9-37.userapi.com/impg/JVdHU6b4Ti5CtGByHvi6wDb1qItwqWH9vHq3XA/V2u2XeEheD4.jpg?size=546x135&quality=96&sign=0b02666ffa8cf826c5ca41039f66599d&type=album)

## product_picture
![](https://sun9-1.userapi.com/impg/kYZa6p9HXxsAwYf1PPiW-I8P6oYLp8h7sxY2WQ/xTXvWb61JiY.jpg?size=550x74&quality=96&sign=02340311485ae1c144a3f6635bc692af&type=album)

## product_type
![](https://sun9-47.userapi.com/impg/WsPaJYUJiBq4ldrxc0q8OGPGXNFqFHx-Rm2zDA/0qg9H5yd0bQ.jpg?size=564x72&quality=96&sign=98fe8a393aa59f965e9b1106fe4245dc&type=album)

## product_enum
![](https://sun9-46.userapi.com/impg/ixfi44Hd3yIjyxAM41gGt4Hp0azaTlIPT_eJGg/pq1e7GJaAao.jpg?size=582x73&quality=96&sign=1ea9421960ec8c0fbe16f35b35622aa8&type=album)

## users
![](https://sun9-65.userapi.com/impg/-c5KQLAXB59NaNgLNP6VFeVyFPATpY-zj2Juyw/4U32yjdI67A.jpg?size=551x153&quality=96&sign=ed580d4c6edc3b14301f9ad17add1382&type=album)

## mail_service
![](https://sun9-5.userapi.com/impg/e-N6JEv-Q0voBEH1Jg_1M9cSutEiAe4gcnUgTw/IlI-0kGmFT4.jpg?size=549x69&quality=96&sign=5904093ab06c71ee629252cd71d338b2&type=album)

## predication
![](https://sun9-69.userapi.com/impg/DEFm7eQLdKEQodFMDxV-NV7YxG3DumyFU2c8qg/Xc4C9U_jDsE.jpg?size=550x89&quality=96&sign=778207efc89e3e20712bba20d07f0575&type=album)

## delivery_price
![](https://sun9-14.userapi.com/impg/OIy6QcVDJCYI3Kd48h7dgqfyZOtuyQxVmz1DIw/WuBG4EyaDaY.jpg?size=546x85&quality=96&sign=b709be7fca174ae549ba808fe40e2a2e&type=album)

## mail_predication
![](https://sun9-23.userapi.com/impg/dsx5TOmMRyt4qyF_YWXospCIEZsoAdd-768JUw/3YE0ch5n4oA.jpg?size=545x65&quality=96&sign=4420566a396bfd83d2e467f3aacb2d6a&type=album)

## mail_delivery_price
![](https://sun9-70.userapi.com/impg/tjlyiela7y_fujQwlC599JuHVEfGHmiDIT-3lQ/PD04_VLx2SY.jpg?size=551x67&quality=96&sign=4ec04c4f29cad2fe6c44da698036007b&type=album)

## orders
![](https://sun9-47.userapi.com/impg/NnkTX7mPdbC_yHy17kYM0d9ezvABJ308wtE4jQ/PQ64L9DViRw.jpg?size=553x239&quality=96&sign=34b2c7aa52ab95a82c6039968f59f539&type=album)

## region
![](https://sun9-20.userapi.com/impg/dKiBPo4zf4awNRYNofZFRHZufwwt1Xrfzj-HZQ/axrsP2fGkJ4.jpg?size=564x68&quality=96&sign=898bbabc2fdb12ea224b48df452ee0a3&type=album)

## artist
![](https://sun9-36.userapi.com/impg/Aneu-rDVibgqeRVfTeG0OWsZS4tfPZsRjEBWRQ/rtHbq7gQcE0.jpg?size=546x110&quality=96&sign=86996b5fe5b22429e6ce9d95af0c3e87&type=album)

## album
![](https://sun9-69.userapi.com/impg/GyCVyFh2b9BHxHPbxHCjzTHjVgRDc4_a_kUUAA/JzqjfwCU8qA.jpg?size=492x149&quality=96&sign=2dac64b0a8c420be84d82b9f2d1164c1&type=album)

## song
![](https://sun9-67.userapi.com/impg/jSK0Nex45KDci3X9DkvN26pGlramKzvYaS1f_A/bBGe_KBcRxE.jpg?size=560x108&quality=96&sign=ab32efe791830d9d91fbce9135b7aaac&type=album)

## album_product
![](https://sun9-74.userapi.com/impg/4WA9S5BeDUAqMGidVzUFd6L-i4nHFbvt9q3qUw/psedU39O6vM.jpg?size=572x69&quality=96&sign=81de6aa183259ff9e31b6f85595c4637&type=album)

## order_status
![](https://sun9-1.userapi.com/impg/MbSQEHA0FU7IuMHGd7sezjLDLha_DkDFtpQf1w/03jem2TPc6g.jpg?size=568x72&quality=96&sign=742f91d4ffdd3a5bccf6d3e2ecdaa446&type=album)

# Физическая структура таблиц БД
![](https://sun9-14.userapi.com/impg/fDJT8Db-m9K7-DIlZNevxG1BmSlYUmGxWa6vXw/5EK34xcyHdc.jpg?size=290x575&quality=96&sign=031ac54345686418bdec9b6c77463629&type=album)

***

### [Предыдущая страница](https://github.com/FloTRidaZ/sin_platform_manager_soft/wiki/Инфологическая-модель-БД) | [Следующая страница](https://github.com/FloTRidaZ/sin_platform_manager_soft/wiki/Создание-объектов-БД)