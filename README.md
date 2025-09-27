## Actor
- Student ID: 22685821
- Full Name: Trịnh Văn Vũ
## Mô tả
- API sử dụng JWT Token Authentication.
- Sử dụng token để truy cập profile
## Cách chạy
- cd token_auth
- node app.js
## Hướng dẫn test Postman 
1. Register → POST /api/auth/register
![register](public/results/register.png)
2. Login → POST /api/auth/login
![login](public/results/login.png)
3. Profile → GET /api/auth/ profile với Authorization: Bearer <token>
![profile](public/results/profile_with_token.png)
4. 