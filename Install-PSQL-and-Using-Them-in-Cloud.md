# Installing PSQL and Using them in Cloud  

`docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' docker-postgres(image name)`  

RESPONSE :  

`23.234.3434.34 [SOME IP ADDRESS] `  

RUN THIS COMMAND TO USE PSQL IN CLOUD:  

`psql -h 23.234.3434.34 -U postgres -p 5432`  