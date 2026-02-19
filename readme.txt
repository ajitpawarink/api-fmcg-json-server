----------------------------------------
Installation

npm install -g json-server
json-server --version
----------------------------------------
Start Server 

json-server --watch db.json --port 3000
----------------------------------------
Api's  to use
    ----------------------------------------
    PRODUCTS APIs
    GET    http://localhost:3000/products
    GET    http://localhost:3000/products/1
    POST   http://localhost:3000/products
    PUT    http://localhost:3000/products/1
    PATCH  http://localhost:3000/products/1

----------------------------------------
Products – Filter / Search / Sort
    GET http://localhost:3000/products?category=Biscuits
    GET http://localhost:3000/products?brand=Nestle
    GET http://localhost:3000/products?price_gte=50&price_lte=150
    GET http://localhost:3000/products?q=noodles
    GET http://localhost:3000/products?title_like=butter
    GET http://localhost:3000/products?_sort=price&_order=asc
----------------------------------------
CUSTOMERS APIs
    GET    http://localhost:3000/customers
    GET    http://localhost:3000/customers/5
    POST   http://localhost:3000/customers
    PUT    http://localhost:3000/customers/5
    PATCH  http://localhost:3000/customers/5
    DELETE http://localhost:3000/customers/5

----------------------------------------
Customers – Filter / Search
    GET http://localhost:3000/customers?city=Pune
    GET http://localhost:3000/customers?full_name_like=patil
    GET http://localhost:3000/customers?q=ajit

----------------------------------------
ORDERS APIs
    GET    http://localhost:3000/orders
    GET    http://localhost:3000/orders/120
    POST   http://localhost:3000/orders
    PUT    http://localhost:3000/orders/120
    PATCH  http://localhost:3000/orders/120
    DELETE http://localhost:3000/orders/120

----------------------------------------
Orders – Filter
    GET http://localhost:3000/orders?customerId=3
    GET http://localhost:3000/orders?productId=5
    GET http://localhost:3000/orders?customerId=3&productId=5
----------------------------------------
Orders – Date Range (2025)
    GET http://localhost:3000/orders?order_date_gte=2025-01-01&order_date_lte=2025-12-31
    GET http://localhost:3000/orders?order_date_like=2025-07

----------------------------------------
RELATIONSHIP APIs (🔥 Very Useful)
    Expand (FK → Object)
    GET http://localhost:3000/orders?_expand=customer
    GET http://localhost:3000/orders?_expand=product
    GET http://localhost:3000/orders?_expand=customer&_expand=product

----------------------------------------
Embed (Parent → Children)
    GET http://localhost:3000/customers?_embed=orders
    GET http://localhost:3000/products?_embed=orders

----------------------------------------
PAGINATION APIs
    GET http://localhost:3000/orders?_page=1&_limit=20
    GET http://localhost:3000/orders?_page=2&_limit=20

----------------------------------------
SORTING APIs
    GET http://localhost:3000/orders?_sort=order_date&_order=desc
    GET http://localhost:3000/customers?_sort=full_name&_order=asc
----------------------------------------
COMBINED (REAL-WORLD)
    GET http://localhost:3000/orders?customerId=3&_sort=order_date&_order=asc
    GET http://localhost:3000/orders?productId=2&_page=1&_limit=10
    GET http://localhost:3000/customers?_embed=orders&_sort=full_name

----------------------------------------
ERROR / EDGE CASES
    GET http://localhost:3000/products/9999
    DELETE http://localhost:3000/orders/9999