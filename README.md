# Curso_SQL_para_analise_de_dados
Básico ao Avançado.

# Exercícios Módulo 5:

**1º** Utilize o dataset público thelook_ecommerce, que está presente no projeto
bigquery-public-data para trazer o identificador único dos usuários, o primeiro
nome, email e idade, ordernados pela data de criação do cadastro.

** --- Tabela user **
```
SELECT
      id,first_name, email,age 
FROM `bigquery-public-data.thelook_ecommerce.users` 
ORDER BY
      created_at ASC;
```

**2º** No mesmo dataset do exercício anterior, extraia os pedidos que tenham status
“Shipped” ou “Processing”

** --- Tabela orders **
```
SELECT * 
FROM `bigquery-public-data.thelook_ecommerce.orders` 
WHERE status = 'Shipped' or status = 'Processing';
```

**3º** Considerando o mesmo exercício anterior, traga os pedidos que sejam foram
criados no dia “2022-04-05” e, ao mesmo tempo, tenham status “Cancelled”

** --- Tabela orders **
```
SELECT *
FROM `bigquery-public-data.thelook_ecommerce.orders` 
WHERE DATE(created_at)='2022-04-05' AND status='Cancelled';
```

**4º** O time de marketing deseja fazer uma campanha em um país específico, com o
mesmo dataset dos itens anteriores. Para isso, eles te pedem os e-mails de todos
os clientes que moram no Brasil.

** --- Tabela user **
```
SELECT email
FROM `bigquery-public-data.thelook_ecommerce.users` 
WHERE country='Brasil';
```

**6º** Vá ao dataset público “baseball” e na tabela “schedules” traga os identificadores
únicos, o nome do time da casa e o nome do time de fora de casa dos jogos em
que a duração foi maior ou igual a 250 minutos e menos de 25 mil espectadores

```
SELECT
      gameId, homeTeamName, awayTeamName
FROM `bigquery-public-data.baseball.schedules` 
WHERE
      duration_minutes >=250 AND attendance <25000;
```

**7º** No mesmo dataset e tabela, retorne os jogos que começaram entre maio e junho
de 2016.

```
SELECT *
FROM `bigquery-public-data.baseball.schedules` 
WHERE (EXTRACT(MONTH FROM startTime)) BETWEEN 5 AND 6
      AND year=2016;
```

**8º** DESAFIO: No mesmo dataset anterior, descubra o nome dos times que tenham
somente 6 caracteres, usando o like. Retorne de forma única.

```
SELECT DISTINCT(homeTeamName)
FROM `bigquery-public-data.baseball.schedules`
WHERE homeTeamName LIKE '______';
```









``
