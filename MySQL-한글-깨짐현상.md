[여기](https://nesoy.github.io/articles/2017-05/mysql-UTF8)

## MySQL 세팅
etc/mysql/my.cnf 에 <br>
```
[client]
default-character-set=utf8

[mysql]
default-character-set=utf8


[mysqld]
collation-server = utf8_unicode_ci
init-connect='SET NAMES utf8'
character-set-server = utf8
```

추가해줘야 함. <br>

기존에 생성되어 있던 데이터베이스에는 반영이 되지 않으므로
```
ALTER DATABASE [DB명] DEFAULT CHARACTER SET utf8;
```
로 직접 바꿔줘야 한다.

## Sequelize 에서 Charset 지정
```
    charset: 'utf8',
    collate: 'utf8_general_ci'
```
 모델 정의에 위와 같은 property를 추가하면 된다.