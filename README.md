# Laravel Online Sales

REST API dan antarmuka toko online berbasis Laravel (autentikasi Sanctum, role customer/admin), di-deploy di Vercel.

## Fitur
- Registrasi dan login (customer dan admin)
- Katalog produk, keranjang, dan checkout
- Manajemen pesanan oleh admin
- Customer membatalkan pesanan `pending` (stok dikembalikan)

## Cara Menjalankan
```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
php artisan serve
```

## Endpoint Utama
| Method | Endpoint | Keterangan |
|--------|----------|------------|
| POST | /api/v1/auth/login | Login |
| POST | /api/v1/checkout | Checkout (customer) |
| PATCH | /api/v1/orders/{order}/cancel | Batalkan pesanan pending |

## Pengujian
```bash
php artisan test
```

## Riwayat Tag
```text
m1-auth-role    Merge branch 'milestone/01-auth-role'
m2-master-product Merge branch 'milestone/02-master-product'
m3-inventory-shipping Merge branch 'milestone/03-inventory-shipping'
m4-storefront   Merge branch 'milestone/04-storefront'
m5-cart         Merge branch 'milestone/05-cart'
m6-checkout     Merge branch 'milestone/06-checkout'
m7-order-admin  Merge branch 'milestone/07-order-admin'
m8-final        Merge branch 'milestone/08-qa'
m9-rest-api     merge: milestone M9 REST API
m10-api-tested  merge: milestone M10 API testing
m11-vercel-live merge: milestone M11 Vercel deployment
```

## Riwayat Commit
```text
* 52d551a (HEAD -> feature/customer-cancel-order, origin/feature/customer-cancel-order) feat: customer cancel order
*   66807db (tag: m11-vercel-live, origin/main, origin/HEAD, main) merge: milestone M11 Vercel deployment
|\  
| * 9378118 (origin/milestone/m11-vercel-deployment, milestone/m11-vercel-deployment) fix error css
| * 6bc9d69 add untracked files
| * 9de0a09 chore(deploy): add Vercel container configuration
|/  
*   5a0d269 (tag: m10-api-tested) merge: milestone M10 API testing
|\  
| * fcba87e (milestone/m10-api-testing) test(api): add catalog auth and checkout feature tests
|/  
*   cf84c26 (tag: m9-rest-api) merge: milestone M9 REST API
|\  
| * 28942a3 (milestone/m9-rest-api) feat(api): add catalog auth checkout and order endpoints
| * 8e93b92 feat(api): add API requests and JSON resources
| * a79dfc3 feat(api): install Sanctum and enable API routing
|/  
* 93573cc fix(views): clean up checkout token and stock index view
*   fafeb34 (tag: m8-final) Merge branch 'milestone/08-qa'
|\  
| * 3907eb8 (milestone/08-qa) fix: resolve final QA findings
| * 687e7aa docs: complete installation and testing guide
|/  
*   788bf55 (tag: m7-order-admin) Merge branch 'milestone/07-order-admin'
|\  
| * 831f5c3 (milestone/07-order-admin) feat(order): add order status workflow and stock rollback on cancel
| * 5b75165 feat(admin): add transaction dashboard and order validation
|/  
*   52a7b48 (tag: m6-checkout) Merge branch 'milestone/06-checkout'
|\  
| * 8750615 (milestone/06-checkout) feat(checkout): add transactional checkout and customer order history
| * 89ae02b feat(order): add order schema and relationships
|/  
*   377021f (tag: m5-cart) Merge branch 'milestone/05-cart'
|\  
| * c463cdd (milestone/05-cart) feat(cart): add session based shopping cart
|/  
*   47fbed3 (tag: m4-storefront) Merge branch 'milestone/04-storefront'
|\  
| * f52f3bb (milestone/04-storefront) feat(storefront): add product detail by slug
| * 4a9b28f feat(storefront): add product catalog filters and pagination
|/  
*   7edc810 (tag: m3-inventory-shipping) Merge branch 'milestone/03-inventory-shipping'
|\  
| * 5b87109 (milestone/03-inventory-shipping) feat(shipping): add shipping service management
| * 32eae10 feat(inventory): add stock movement and stock-in transaction
|/  
*   be34b3c (tag: m2-master-product) Merge branch 'milestone/02-master-product'
|\  
| * 6816451 (milestone/02-master-product) feat(admin): add category management
| * d85ea51 feat(admin): add product management with image upload
| * e8bf275 feat(catalog): add category and product schema
|/  
*   bde70e2 (tag: m1-auth-role) Merge branch 'milestone/01-auth-role'
|\  
| * e807e55 (milestone/01-auth-role) feat(auth): add role middleware and admin seeder
| * 24d9059 feat(auth): add customer registration and login
|/  
* 453c4a5 chore: initialize Laravel online sales project
```