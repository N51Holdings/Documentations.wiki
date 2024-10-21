# Wultra Setup 

## 1. Installing Server Side Components

### a. Login to Jfrog Artifact Registry and Pull Docker Image

`docker login wultra.jfrog.io`  
`docker pull wultra.jfrog.io/wultra-docker/powerauth-cloud:1.8.2`  

look for the latest version and pull it

### b. Setting Up Database

1. Download Postgres / [Run Docker Image](https://github.com/N51Holdings/Documentations/wiki/Run-Postgres-Docker-Image-and-Setting-Up)  
2. [Install PSQL and using them in cloud](https://github.com/N51Holdings/Documentations/wiki/Install-PSQL-and-Using-Them-in-Cloud)    
3. Setup PATH in MAC/Windows [local]  
4. Connect to PostgreSQL as the superuser  
     `psql -U postgres`  
5. Create the 'powerauth' database  
     `CREATE DATABASE powerauth;`  
6. Create the 'powerauth' user with an encrypted password  
     `CREATE USER powerauth WITH ENCRYPTED PASSWORD 'your-secure-password';`  
7. Grant all privileges on the 'powerauth' database to the 'powerauth' user  
     `GRANT ALL PRIVILEGES ON DATABASE powerauth TO powerauth;` 
8. Connect to the 'powerauth' database  
      `\c powerauth`  
9. Grant all privileges on the 'public' schema to the 'powerauth' user  
      `GRANT ALL ON SCHEMA public TO powerauth;`  

### b. Running The Power Auth Image

1. [Create env.list](https://github.com/N51Holdings/Documentations/wiki/env.list)  
2. Run this Command to run the image  
```bash
docker run --env-file ./env.list -p 8080:8080 wultra.jfrog.io/wultra-docker/powerauth-cloud:1.8.2
```

### b. Additional Database Configuration (Adding Admin)

1. Connect to Powerauth Database  
   `\c powerauth`  
2. Verify the 'pa_cloud_user' table schema -- This ensures that the table has the necessary columns  
   `\d pa_cloud_user`  
3. If the 'password' column does not exist, add it  
   `ALTER TABLE pa_cloud_user ADD COLUMN password VARCHAR(255);`
4. Insert the 'system-admin' user with a BCrypt-hashed password 



