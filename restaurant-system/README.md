# Joyeuse's Restaurant Order System

A web app that connects the front of the restaurant to the kitchen in real time. Front-of-house staff enter orders, the kitchen sees them without refreshing the page, and item statuses flow back to the front as food is prepared. The app is deployed on Render.

## How an order flows

```mermaid
sequenceDiagram
    participant F as Front of House
    participant S as Server
    participant K as Kitchen Display
    F->>S: Send to Kitchen (items, table, order type, notes)
    S->>S: Validate, price and save the order
    S-->>K: order_new (ticket appears)
    S-->>F: order_new (added to Recent Orders)
    K->>S: Start / Ready / Served on an item
    S->>S: Save status and recalculate total
    S-->>F: order_update
    S-->>K: order_update
```

1. **Build the order.** Staff browse the menu by category or search, tap items into the cart, choose a table and order type (dine-in, takeout or delivery), and add notes such as allergies.
2. **Send it.** The server checks the request, takes prices from the menu when none is supplied, saves the order and announces it to connected screens.
3. **Cook it.** The ticket appears on the kitchen screen. Each item has its own status.
4. **Track it.** The Recent Orders strip on the front screen updates as item statuses change.
5. **Close it.** A served item leaves the kitchen screen, and the ticket clears once no active items remain.

### Item statuses

`pending` → `in_progress` → `ready` → `served`

The kitchen buttons are **Start**, **Ready** and **Served**. An item can also be marked `cancelled` through the API, which removes it from the order total.

## Who uses it

| Role | Screen | What they can do |
|---|---|---|
| Front | `/front` | Take orders and follow their progress |
| Kitchen | `/kitchen` | View active tickets and update item statuses |
| Admin | `/admin/dashboard` | See today's and this week's revenue, today's order count and recent orders; add and remove staff accounts. Admins can also open the front and kitchen screens |

Everyone signs in at `/login` and is sent to the screen for their role.

## Architecture

- **Backend:** Flask, with SQLAlchemy models and Flask-Login sessions
- **Real time:** Flask-SocketIO
- **Frontend:** server-rendered templates with JavaScript
- **Database:** SQLite by default; MySQL through `DATABASE_URL`
- **Production:** Docker and Gunicorn with a single eventlet worker

Changes are made through the JSON API. The server saves them, then broadcasts a Socket.IO event (`order_new`, `order_update`, `order_replaced` or `order_delete`).

### Data model

| Table | Holds |
|---|---|
| `Employee` | Staff logins, hashed passwords and roles |
| `Product` | Menu items, prices and categories |
| `Orders` | Order type, date and total |
| `Order_Line` | Item, quantity, price, instructions, status and table number |
| `Customer` | Optional customer record that an order can reference through the API |

### API

| Method | Path | Role | Purpose |
|---|---|---|---|
| GET | `/api/products` | signed in | List menu items |
| GET | `/api/orders?active=1` | signed in | List orders (`active` filter optional) |
| GET | `/api/orders/<id>` | signed in | Get one order |
| POST | `/api/orders` | front, admin | Create an order |
| PUT/PATCH | `/api/orders/<id>` | admin | Change order type or total |
| PUT | `/api/orders/<id>/lines` | front, admin | Replace all items in one transaction |
| POST | `/api/order_lines` | front, admin | Add an item to an order |
| PATCH | `/api/order_lines/<id>/status` | front, kitchen, admin | Update an item's status |
| DELETE | `/api/orders/<id>` | admin | Delete an order |
| GET/POST | `/admin/api/users` | admin | List or create staff |
| GET/PUT/PATCH/DELETE | `/admin/api/users/<id>` | admin | View, change or remove a staff account |

## Run it locally

Requires Python 3.11.

```bash
cd restaurant-system
python3.11 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python scripts/seed_demo.py        # creates demo accounts and a starter menu
python run.py                      # http://localhost:8000
```

No `.env` file is needed for local development; the app uses a local SQLite file. Demo account details are in `scripts/seed_demo.py` and are for local use only.

## Project layout

```
restaurant-system/
├── app/          # models, routes, auth, admin, validation, Socket.IO
├── templates/    # login, front, kitchen and admin screens
├── static/       # styles and media
├── scripts/      # seeding, admin creation, MySQL-to-SQLite migration
├── deploy/       # Gunicorn and systemd files
├── Dockerfile
└── render.yaml
```

## Deployment

See [DEPLOY.md](DEPLOY.md).
