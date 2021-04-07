# Почему Microsoft SQL Server
1. Легконастраиваема СУБД. Довольно легко настроить сервер для общего доступа и разрешить экземпляру использовать файловые потоки;
2. Файловые таблицы. Удобный инструмент для хранения файлов на сервере;
3. Особенности Transact-SQL. Главной особенностью Transact-SQL является возможность создания переменных во время запроса;
4. Интегрируемость. Легко интегрировать в проекты, разрабатывающиеся на популярных ЯП: C++, C#, Java;
5. Кроссплатформенность;
6. Наличие информативной документации по настройке и использованию СУБД на официальном форуме Microsoft.

# Проектирование запроса на создание таблиц в БД
USE sin_platform_db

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

# Физическая структура таблиц БД
![](https://sun9-14.userapi.com/impg/fDJT8Db-m9K7-DIlZNevxG1BmSlYUmGxWa6vXw/5EK34xcyHdc.jpg?size=290x575&quality=96&sign=031ac54345686418bdec9b6c77463629&type=album)

***

### [Предыдущая страница](https://github.com/FloTRidaZ/sin_platform_manager_soft/wiki/Инфологическая-модель-БД) | [Следующая страница](https://github.com/FloTRidaZ/sin_platform_manager_soft/wiki/Создание-объектов-БД)