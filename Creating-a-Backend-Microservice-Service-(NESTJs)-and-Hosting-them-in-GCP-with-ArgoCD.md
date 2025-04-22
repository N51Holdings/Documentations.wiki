# Creating a Backend Service and Hosting them in GCP with ArgoCD


## Creating a NESTJs Microservices

```bash
npm i -g @nestjs/cli
nest new project-name
```

## Change Main.ts

```typescript
//main.ts
import { Logger } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { NestFactory } from '@nestjs/core';
import { MicroserviceOptions, Transport } from '@nestjs/microservices';
import { AppModule } from './app.module';

const logger = new Logger('Main');

async function bootstrap() {
  const appContext = await NestFactory.createApplicationContext(AppModule);
  const configService = appContext.get(ConfigService);

  const transportUrl = configService.get<any>('RMQ_TRANSPORT_URL');
  const queueName = configService.get<any>('RMQ_QUEUE_NAME');
  const appName = configService.get<any>('APP_NAME');

  appContext.close();

  const app = await NestFactory.createMicroservice<MicroserviceOptions>(
    AppModule,
    {
      transport: Transport.RMQ,
      options: {
        urls: [transportUrl],
        queue: queueName,
        queueOptions: {
          durable: false,
        },
      },
    },
  );
  logger.log(appName + ' is listening ... on host: Queue: ' + queueName);
  await app.listen();
}
bootstrap();
```

## Change App.module

```typescript
import { Module } from '@nestjs/common';
import { ConfigModule, ConfigService } from '@nestjs/config';
import { AppController } from './app.controller';
import { AppService } from './app.service';
import { MongooseModule } from '@nestjs/mongoose';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
    }),
    MongooseModule.forRootAsync({
      imports: [ConfigModule],
      inject: [ConfigService],
      useFactory: async (config: ConfigService) => ({
        uri: config.get<string>('MONGODB_URI'),
      }),
    }),
    // Modules Used Here
  ],
  controllers: [AppController],
  providers: [AppService],
})
export class AppModule {}
```

## Add Env

```env
APP_NAME=CLASSIC_INVEST_NOW

APP_FRONTEND_URL="https://staging.n51.io/"

#MongoDB
MONGODB_URI=

# RabbitMQ
RMQ_QUEUE_NAME=n51_service_name_queue
RMQ_TRANSPORT_URL=amqp://guest:guest@0.0.0.0:5672
RMQ_USER_QUEUE_NAME=n51_user_queue
```

### Install Microservice Dependencies

```bash
yarn add @nestjs/config @nestjs/microservices @nestjs/mongoose mongoose amqplib amqp-connection-manager
```


## Add cloudbuild.yaml file

> Remeber to change the service name

```yaml
# Logging option
options:
  logging: CLOUD_LOGGING_ONLY

substitutions:
  _ENV: prod
  _IMAGE_NAME: template-service
# [START cloudbuild_quickstart_build]
steps:
  - name: 'gcr.io/cloud-builders/docker'
    args:
      [
        'build',
        '--cache-from',
        'asia-southeast1-docker.pkg.dev/n51-platfrom/repo/$_IMAGE_NAME:latest',
        '-t',
        'asia-southeast1-docker.pkg.dev/n51-platfrom/repo/$_IMAGE_NAME:$SHORT_SHA',
        '-t',
        'asia-southeast1-docker.pkg.dev/n51-platfrom/repo/$_IMAGE_NAME:latest',
        '-t',
        'asia-southeast1-docker.pkg.dev/n51-platfrom/repo/$_IMAGE_NAME:develop',
        '.',
      ]
images:
  [
    'asia-southeast1-docker.pkg.dev/n51-platfrom/repo/$_IMAGE_NAME:$SHORT_SHA',
    'asia-southeast1-docker.pkg.dev/n51-platfrom/repo/$_IMAGE_NAME:latest',
    'asia-southeast1-docker.pkg.dev/n51-platfrom/repo/$_IMAGE_NAME:develop',
  ]
# [END cloudbuild_quickstart_build]
```
## Add Docker

```dockerfile
###################
# BUILD FOR LOCAL DEVELOPMENT
###################

FROM node:20-bullseye-slim AS development

WORKDIR /usr/src/app

COPY package*.json ./

RUN npm install

COPY . . 

RUN npm run build

###################
# PRODUCTION
###################

FROM node:20-bullseye-slim as production

ARG NODE_ENV=production
ENV NODE_ENV=${NODE_ENV}

WORKDIR /usr/src/app

COPY package*.json ./

RUN yarn install --only=prod

COPY . .

COPY --from=development /usr/src/app/dist ./dist

CMD ["node", "dist/main"]
```

## Creating K8s in Organization

> [Create a new repository in N51 Organization](https://github.com/organizations/N51Holdings/repositories/new) \
> Choose `N51Holdings/k8s-template-service` as template and create them \
> Replace `template` with service name and `namespace` with `n51` \

## Save the Config command in Docker Repository

```bash
kubectl create configmap n51-classic-invest-service-config \
--from-literal=APP_NAME=CLASSIC_INVEST_NOW \
--from-literal=MONGODB_URI=[MONGODB URI] \
--from-literal=RMQ_QUEUE_NAME=n51_classic_invest_queue \
--from-literal=RMQ_TRANSPORT_URL=[TRANSPORT URL] \
-n n51-services
```

## Login to ArgoCD

1. [Login to ArgoCD](https://staging-deployment.n51.io/login?return_url=https%3A%2F%2Fstaging-deployment.n51.io%2Fapplications%3FappNamespace%3Dargocd%26showFavorites%3Dfalse%26proj%3D%26sync%3D%26autoSync%3D%26health%3D%26namespace%3D%26cluster%3D%26labels%3D)

## Connect Repository

1. Go To Settings
2. Connect Repo
3. **Name** : Service Name {Example : classic-invest-service}
4. **Project** - Default
5. Copy K-8s Repository URL as SSH and paste in **Repository URL**
6. Copy Argo SSH Key from here [Argo SSH](https://github.com/N51Holdings/docker/blob/main/argo_ssh.key) and paste it into **SSH private key data**
7. Enter Connect



## Creating new Application

1. Go to Settings
2. Then Application
3. Click + New App
4. Click Edit as YAML
5. Go to K8s Repository > application.yaml and copy this and paste it in the above step
6. Set Project Name as Default
6. Set Repo URL as k8s URL
7. Set PATH as development/Production
6. Go Down > **Cluster URL**  choose NAME (in cluster)
7. Then click CREATE

---

## Creating Config

1. Open GCP
2. Go to Kubernetes Engine > [Clusters](https://console.cloud.google.com/kubernetes/list/overview?project=n51-platfrom)
3. Choose N51-Staging/Production
4. Choose Conect
5. Run in Cloud Shell
6. Press Enter
7. Press Authorize
8. Copy the create kubernetes config command from docker repo
9. Close the shell
---

## Connect Repositories in GCP

1. Go to Cloud Build
2. Navigate to Triggers in side navbar
3. Connect Repositories
4. Select source code management provider - Github > Continue > Auh
5. Select Backend Service Source Code Repository and Connect
6. Click Create Trigger
7. **Name **- service-name
8. Description - Development
9. Create
10. Go to Triggers
11. Choose your service and click RUN
12. Then Run Trigger

## To Create Another for Production

1. Connect Repository
2. Create Application [**REMEMBER TO CHANGE THE PATH TO PRODUCTION**] 
3. Create Config
---