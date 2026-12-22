# Little Lemon API

Practice project from the Meta Back-End Developer certificate. A REST API for a fictional restaurant: menu, carts and orders, with customer, manager and
delivery roles. [littlelemon](https://github.com/yousefmfawzy/littlelemon) is the later version
with web pages and table bookings.

## Run it

You need Python 3.12. It uses SQLite.

```bash
git clone https://github.com/yousefmfawzy/littlelemonapi.git
cd littlelemonapi
python -m venv .venv
source .venv/bin/activate       # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cd LittleLemon
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

## API

| Endpoint | Method | Who | Purpose |
|---|---|---|---|
| `/api/users/` | POST | everyone | Register |
| `/api/users/me/` | GET | logged in | Own account |
| `/auth/token/login/` | POST | everyone | Get a token |
| `/api/groups/manager/users/`, `/api/groups/delivery-crew/users/` | GET | admin | List the members |
| `/api/users/<id>/groups/` | POST, DELETE | admin | Add a user to a group or remove them (`group_name`) |
| `/api/categories/` | GET | everyone | List categories |
| `/api/categories/` | POST, DELETE | manager | Add or delete a category |
| `/api/menu-items/` | GET | everyone | List, filter and sort, for example `?category=1&ordering=price` |
| `/api/menu-items/` | POST | manager | Add an item |
| `/api/menu-items/<id>/` | GET | everyone | One item |
| `/api/menu-items/<id>/` | PUT, PATCH, DELETE | manager | Change or delete an item |
| `/api/users/carts/menu-item/<id>/` | POST | logged in | Add an item to the cart (`quantity`) |
| `/api/users/carts/me/` | GET | logged in | Show the cart |
| `/api/users/carts/me/flush/` | DELETE | logged in | Empty the cart |
| `/api/orders/` | GET, POST | logged in | List orders, or order what is in the cart |
| `/api/orders/<id>/` | GET, PUT, PATCH, DELETE | depends on the role | Read, change, assign or deliver an order |

Send the token as `Authorization: Token <token>`. Managers see all orders and assign them to the
delivery crew; the delivery crew sees its own orders and marks them delivered; customers see their
own orders. Logged-in users can send 20 requests a minute and everyone else 10.

The project uses two groups, `manager` and `delivery-crew`. Create them in the admin at `/admin/`.

`Insomnia_2024-11-29` is an Insomnia export with sample requests.

## Tests

```bash
python manage.py test
```

They cover cart and order totals, wrong input and the role checks.
