Загрузка базы FAPI в MySQL

1. Создание таблицы:

CREATE TABLE fapi_2017_10 (
  Id int(11) NOT NULL AUTO_INCREMENT,
  brand varchar(255) NOT NULL DEFAULT '',
  number varchar(105) NOT NULL DEFAULT '',
  brand_cross varchar(255) NOT NULL DEFAULT '',
  number_cross varchar(255) NOT NULL DEFAULT '',
  PRIMARY KEY (Id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

2. Загрузка данных:

LOAD DATA INFILE 'd:/dump_full1.txt' IGNORE INTO TABLE fapi.fapi_2017_10 CHARACTER SET utf8 FIELDS TERMINATED BY ';' (brand,number,brand_cross,number_cross);
