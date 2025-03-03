# Wultra Setup 

## 1. Installing Server Side Components

### a. Login to Jfrog ([Credentials](https://docs.google.com/document/d/1sgJKjz0QXedsNmamNGQmGqTAtkkBLLt3Ms2QwBCTHHo/edit?tab=t.0#heading=h.1yi76brugyiu)) Artifact Registry and Pull Docker Image

```bash
docker login wultra.jfrog.io
docker pull wultra.jfrog.io/wultra-docker/powerauth-cloud:1.8.2
```
Look for the latest version and pull it.

### b. Setting Up Database

1. Download Postgres / [Run Docker Image](https://github.com/N51Holdings/Documentations/wiki/Run-Postgres-Docker-Image-and-Setting-Up)  
2. [Install PSQL and using them in cloud](https://github.com/N51Holdings/Documentations/wiki/Install-PSQL-and-Using-Them-in-Cloud)    
3. Setup PATH in MAC/Windows [local]  
4. Connect to PostgreSQL as the superuser:  
   ```bash
   psql -U postgres
   ```
5. Create the 'powerauth' database:  
   ```sql
   CREATE DATABASE powerauth;
   ```
6. Create the 'powerauth' user with an encrypted password:  
   ```sql
   CREATE USER powerauth WITH ENCRYPTED PASSWORD 'your-secure-password';
   ```
7. Grant all privileges on the 'powerauth' database to the 'powerauth' user:  
   ```sql
   GRANT ALL PRIVILEGES ON DATABASE powerauth TO powerauth;
   ```
8. Connect to the 'powerauth' database:  
   ```bash
   \c powerauth
   ```
9. Grant all privileges on the 'public' schema to the 'powerauth' user:  
   ```sql
   GRANT ALL ON SCHEMA public TO powerauth;
   ```

### c. Running The Power Auth Image

1. [Create env.list](https://github.com/N51Holdings/Documentations/wiki/env.list)  
2. Run this command to start the image:  
   ```bash
   docker run -d --env-file ./env.list -p 8080:8080 wultra.jfrog.io/wultra-docker/powerauth-cloud:1.8.2
   ```

### d. Additional Database Configuration (Adding Admin)

1. Connect to the Powerauth Database:  
   ```bash
   \c powerauth
   ```
2. Verify the 'pa_cloud_user' table schema to ensure that the table has the necessary columns:  
   ```bash
   \d pa_cloud_user
   ```
3. If the 'password' column does not exist, add it:  
   ```sql
   ALTER TABLE pa_cloud_user ADD COLUMN password VARCHAR(255);
   ```
4. Insert the 'system-admin' user with a BCrypt-hashed password ([How to create Hashed Password](https://github.com/N51Holdings/Documentations/wiki/BCrypt-Password-Create)):  
   ```sql
   INSERT INTO pa_cloud_user (id, username, userpassword, enabled) 
   VALUES (nextval('pa_cloud_user_seq'), 'system-admin', '$2b$12$Og.Fm4PbR5V9lEPOo1KsgeMlfYqB.Auu2fWUcd1ZC90uychUlWb4C', true);
   ```
5. Assign 'ROLE_ADMIN' authority to the 'system-admin' user:  
   ```sql
   INSERT INTO pa_cloud_user_authority (id, user_id, authority)
   VALUES (
       nextval('pa_cloud_user_authority_seq'),
       (SELECT id FROM pa_cloud_user WHERE username = 'system-admin'),
       'ROLE_ADMIN'
   );
   ```
6. Exit the PSQL Shell:  
   ```bash
   \q
   ```

## 2. Creating Integration System User and Verification

### Create an integration system user via the PowerAuth Cloud API
*Replace 'YourSecurePassword' with the plaintext password you set for 'system-admin'*
```bash
curl -X 'POST' \
  'http://localhost:8080/powerauth-cloud/admin/users' \
  -u system-admin:YourSecurePassword \
  -H 'Content-Type: application/json' \
  -d '{
  "username": "integration-user"
}'
```

### Optional Step: Verify the integration user creation in PostgreSQL
Reconnect to PostgreSQL and check the 'pa_cloud_user' table:
```bash
psql -U powerauth -d powerauth
```

-- Inside psql, execute:
```sql
SELECT * FROM pa_cloud_user WHERE username = 'integration-user';
```

-- Exit psql:
```bash
\q
```
