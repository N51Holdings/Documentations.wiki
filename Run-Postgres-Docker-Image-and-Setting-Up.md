## For Default User use this command

```bash
docker run -d \
  --name my_postgres_container \
  -e POSTGRES_PASSWORD=mysecretpassword \
  -p 5432:5432 \
  postgres:latest
```

### POSTGRES_USER = postgres [default] 

## For Custom User

```bash
docker run -d \
  --name my_postgres_container \
  -e POSTGRES_USER=my_custom_user \
  -e POSTGRES_PASSWORD=mysecretpassword \
  -p 5432:5432 \
  postgres:latest
```


