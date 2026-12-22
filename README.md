# Цветочный магазин

Учебный интернет-магазин на Symfony 6.4: витрина с карточками цветов, корзина, оформление заказа и админ-панель для товаров, заказов и склада.

## Что есть

- витрина: список цветов с фотографиями, ценой и описанием;
- корзина в сессии пользователя;
- оформление заказа с номером телефона;
- админ-панель: добавление и удаление цветов, загрузка изображений;
- склад: приход товара;
- заказы: список, смена статуса, удаление;
- регистрация и вход администратора.

## Стек

PHP 8.1+, Symfony 6.4, Doctrine ORM, Twig, MySQL 8.

## Запуск

```bash
git clone https://github.com/vegas007gof/flower-shop.git
cd flower-shop

# MySQL в Docker: база flowerSite, пользователь root, пароль root
docker compose up -d

composer install
php bin/console doctrine:migrations:migrate
symfony serve
```

Параметры базы уже лежат в `.env`. Для своей конфигурации создайте `.env.local` и переопределите `DATABASE_URL`.

Проект откроется на http://127.0.0.1:8000/. Доступ к `/admin` есть только у пользователей с ролью `ROLE_MASTER`.

## Структура

```text
src/Controller/    каталог, корзина, админка, вход
src/Entity/        Flower, Cart, Order, Storage, File, User
migrations/        миграции Doctrine
templates/         Twig-шаблоны
public/            точка входа и изображения
```

## Лицензия

MIT.
