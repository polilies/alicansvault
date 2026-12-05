 https://catalog.us-east-1.prod.workshops.aws/join?access-code=f2c5-09c930-f0

https://catalog.us-east-1.prod.workshops.aws/workshops/c82e97f7-cd68-48b0-8d1a-56e88cc12e65/en-US

https://github.com/awslabs/agent-plugins

claude --continue --> onceki session ile kaldigi yerden baslayip devam edilmesini sagliyor. 

Task3 API Gateway de kaldim. 
----------------------------------------- WORDS
discrete - ayri /ornek : break the design into discrete tasks

![[Pasted image 20261105203936.png]]
invoke

![[Pasted image 20261105204910.png]]

![[Pasted image 20261105205509.png]]

![[Pasted image 20261105205923.png]]
![[Pasted image 20261105210150.png]]


![[Pasted image 20261105210331.png]]


![[Pasted image 20261105210610.png]]


Bir proje baglaminda üc ayri dosya olusturulmasi fayda saglamakta. 
- requirements.md , design.md, tasks.md
- requirements.md icinde user story ve Acceptance criteria yer almali;
```text
**User Story:** As a [role], I want to [action] so that [benefit].

**Acceptance Criteria:**
1. WHEN [condition], THE System SHALL [behavior]
2. WHEN [condition], THE System SHALL [behavior]
```

- ornek verecek olursak
	- devops mühendisi olarak, <IP'li makineye diger makinelerin güncellemelerini alabilmeleri icin squid kurmak istiyorum.
	- Acceptence Criteria
		- tanimli IP ler disinda istek geldiginde, system engellemeli
		- tanimli IP'lerden istek geldiginde, sistem route edilen IP'ye yonlendirmeli

For our Users Service, think about what the API needs to do:

- **CRUD operations**: create, read, update, delete user records
- **Authentication**: only authorized callers can access the API
- **Data storage**: records persist in a database

Tip: Start with the obvious, then refine

Your first draft does not need to be perfect. Write the requirements you know, then ask yourself: "What happens when the user ID is missing? What format should timestamps use? What response code does a delete return?" Each question you answer now is a bug you prevent later.

## Tasks.md
Break the design into discrete tasks you can implement and verify one at a time. Good tasks are:

- **Ordered**: respect dependencies (create the database before the function that reads it)
- **Verifiable**: each task ends with a way to confirm it worked
- **Small**: one logical change per task (not "build everything")

The implementation prompts on the next page refer to your task groups by name. Organize `tasks.md` as these six groups, in this order:

1. Task 1: Infrastructure Foundation
2. Task 2: Business Logic (CRUD Lambda)
3. Task 3: API Gateway
4. Task 4: Authentication
5. Task 5: End-to-End Verification
6. Task 6: Unit Tests

## Claude /plane mode
### promt

I need to build a serverless Users Service MVP with these characteristics:
- RESTful API for CRUD operations on user records: GET /users, POST /users, GET /users/{userid}, PUT /users/{userid}, DELETE /users/{userid}
- User records hold a server-generated userid, name, email, createdAt, and updatedAt. POST and PUT require a non-empty name and email; DELETE returns 200 with an empty JSON object; unknown users get 404
- One CRUD Lambda function (Python 3.13) that routes requests by httpMethod and resource
- DynamoDB table with userid (String) as partition key and PAY_PER_REQUEST billing
- Amazon API Gateway REST API (v1), defined with an OpenAPI 3.0 body in infrastructure/api-gateway.tf, stage name prod
- JWT authentication using Amazon Cognito and a Lambda TOKEN authorizer that accepts only access tokens issued for this app client (token_use and client_id), verifies the token signature against the Cognito JWKS (cached at module level), and returns a policy covering every method in the stage
- The API rejects unauthenticated requests from its first deployment: until the authorizer exists, every method uses IAM authorization (AWS_IAM)
- Structured JSON logs and AWS X-Ray tracing on both Lambda functions and the API stage, JSON access logs on the stage, and CORS headers on API Gateway's own error responses (DEFAULT_4XX and DEFAULT_5XX gateway responses)
- Terraform for infrastructure, with the .tf files in the infrastructure/ directory, the Lambda source under src/, and Lambda dependencies installed into build/ at packaging time
- Unit tests with pytest and moto 5 (mock_aws) for both Lambda functions

Help me write three specification files for an MVP that fits a 60-minute workshop:
1. specs/users-service/requirements.md - about four user stories with testable WHEN ... SHALL acceptance criteria
2. specs/users-service/design.md - architecture, components, and data flow
3. specs/users-service/tasks.md - exactly six task groups in this order, each with 3 to 6 checkbox subtasks ("- [ ]") ending in a verification step:
   Task 1: Infrastructure Foundation
   Task 2: Business Logic (CRUD Lambda)
   Task 3: API Gateway
   Task 4: Authentication
   Task 5: End-to-End Verification
   Task 6: Unit Tests
   Every task group that adds infrastructure ends with terraform apply and a check against the deployed resources with the AWS CLI or curl. Unit tests arrive in Task 6, so no earlier verification step runs pytest.

Keep the scope to the MVP: no search endpoint, no secondary indexes, no admin-only rules. Draft each file and let me review before saving.



------------------------------------------------------------------------Requirements.md
# Requirements: Serverless Users Service

## User Stories

### Requirement 1: User Record Management

**User Story:** As an API consumer, I want to create, read, update, and delete user
records so that I can manage user data programmatically through a consistent API.

#### Acceptance Criteria

1. WHEN a POST request is sent to `/users` with a JSON body holding a non-empty `name` and
   `email`, THE System SHALL create a user record with a server-generated UUID as `userid`
   and return it with HTTP 201
2. WHEN a POST or PUT request body is not a JSON object, or lacks a non-empty string `name`
   or `email`, THE System SHALL return HTTP 400
3. WHEN a GET request is sent to `/users`, THE System SHALL return all user records
4. WHEN a GET request is sent to `/users/{userid}`, THE System SHALL return that user record,
   or HTTP 404 if it does not exist
5. WHEN a PUT request is sent to `/users/{userid}`, THE System SHALL replace the record's
   `name` and `email`, keep its `userid` and `createdAt`, and return HTTP 404 if the record
   does not exist
6. WHEN a DELETE request is sent to `/users/{userid}`, THE System SHALL remove the record
   and return HTTP 200 with an empty JSON object, or return HTTP 404 if it does not exist
7. THE System SHALL store only `userid`, `name`, `email`, `createdAt`, and `updatedAt`
   (ISO 8601, UTC), and ignore any other fields in a request body
8. ALL API responses, including API Gateway's own error responses, SHALL include the
   `Access-Control-Allow-Origin: *` header
9. WHEN a DynamoDB call fails, THE System SHALL return HTTP 500 with a generic message and
   log the details

### Requirement 2: Authentication

**User Story:** As a system administrator, I want all API endpoints protected by JWT
authentication so that only authorized users can access or modify user data.

#### Acceptance Criteria

1. THE Authentication_Service SHALL use Amazon Cognito as the identity provider
2. THE API SHALL reject unauthenticated requests from its first deployment: with HTTP 403
   while every method uses IAM authorization (before the Lambda authorizer exists), and
   with HTTP 401 for a request without a valid `Authorization` header afterwards
3. THE Authorizer SHALL accept only access tokens (`token_use` = `access`) that the
   service's user pool (`iss`) issued for the application client (`client_id`), and SHALL
   verify each token's signature using the Cognito JWKS endpoint
4. THE Authorizer SHALL cache the JWKS public keys at module level, so it fetches them only
   on a cold start
5. THE Cognito User Pool SHALL support email/password authentication
   (USER_PASSWORD_AUTH flow)
6. THE Authorizer SHALL return a policy that covers every method in the API stage, so a
   cached authorization result is valid for all endpoints
7. THE Authorizer SHALL log why it rejected a token, and SHALL never log the token itself

### Requirement 3: Data Storage

**User Story:** As a developer, I want user data stored in a managed NoSQL database so
that storage scales automatically without capacity planning.

#### Acceptance Criteria

1. THE System SHALL store user records in DynamoDB with `userid` (String) as partition key
2. THE DynamoDB table SHALL use PAY_PER_REQUEST billing mode

### Requirement 4: Observability

**User Story:** As an operator, I want structured logs and traces for every request so
that I can find out what happened to a specific call.

#### Acceptance Criteria

1. THE Lambda functions SHALL write JSON logs, with one INFO line per request that names
   the route and never contains the request's `Authorization` header
2. THE Lambda functions and the API stage SHALL have AWS X-Ray active tracing
3. THE API stage SHALL write JSON access logs to Amazon CloudWatch Logs


------------------------------------------------------------------------design.md
# Design: Serverless Users Service

## Architecture Overview

```
Client
  │
  ▼
API Gateway (REST, v1)
  │  Authorization header
  ├──────────────────────▶ Lambda Authorizer ──▶ Cognito JWKS
  │  (on valid JWT)
  ▼
Lambda (CRUD) ──▶ DynamoDB Table
```

All resources are deployed to a single AWS region. Infrastructure is defined with Terraform in
`infrastructure/`, and the Lambda source lives under `src/`.

## Components

### DynamoDB Table

- Partition key: `userid` (String)
- Billing mode: PAY_PER_REQUEST
- Table name should use a consistent prefix to avoid naming collisions

### Lambda: CRUD Function

- **Runtime**: Python 3.13 on arm64
- **Environment**: `USERS_TABLE_NAME` (DynamoDB table name)
- **Permissions**: DynamoDB GetItem, PutItem, DeleteItem, Scan on the Users table
- **Route dispatch**: uses `httpMethod` and `resource` from the API Gateway event
- **Record**: `userid` (uuid4, generated by the function), `name`, `email`, `createdAt`,
  `updatedAt`
- **Observability**: JSON log format, one log line per request naming the route, and X-Ray
  active tracing

### Lambda: Authorizer

- **Runtime**: Python 3.13 on arm64, with PyJWT and `cryptography` for RS256 signatures
- **Packaging**: the source plus its dependencies, installed into `build/` at packaging time
  (never into `src/`)
- **Environment**: `USER_POOL_ID`, `CLIENT_ID`
- **Type**: Token authorizer (reads `Authorization` header)
- **Validation**: the signature against the pool's JWKS, then `iss`, `exp`,
  `token_use` = `access`, and `client_id`
- **Caching**: JWKS public keys cached at module level (outside handler)
- **Policy**: Allow on `arn:aws:execute-api:<region>:<account>:<api-id>/<stage>/*/*`, because
  API Gateway caches the authorizer result and reuses it for other endpoints
- **Context**: `userId` (the `sub` claim) and `username`

### API Gateway

- REST API defined with OpenAPI 3.0 body in `infrastructure/api-gateway.tf`
- Stage name: `prod`, with X-Ray tracing and JSON access logs. REST API logging needs the
  account-level API Gateway CloudWatch Logs role (`aws_api_gateway_account`)
- All endpoints use a Lambda token authorizer security scheme
- Until the authorizer is deployed (Task 4), every method uses IAM authorization (`AWS_IAM`),
  so unsigned requests are rejected with 403 instead of reaching the Lambda function
- Gateway responses `DEFAULT_4XX` and `DEFAULT_5XX` add the CORS headers to API Gateway's
  own errors

#### Endpoints

| Method | Path | Integration |
|--------|------|-------------|
| GET | `/users` | Lambda proxy (CRUD function) |
| POST | `/users` | Lambda proxy (CRUD function) |
| GET | `/users/{userid}` | Lambda proxy (CRUD function) |
| PUT | `/users/{userid}` | Lambda proxy (CRUD function) |
| DELETE | `/users/{userid}` | Lambda proxy (CRUD function) |

### Cognito

- User Pool with email as username attribute
- User Pool Client with `ALLOW_USER_PASSWORD_AUTH`, `ALLOW_USER_SRP_AUTH`, and
  `ALLOW_REFRESH_TOKEN_AUTH`, and no client secret

## Data Flow: Create User

```
1. Client → POST /users  (Authorization: Bearer <access token>)
2. API Gateway → Lambda Authorizer (validate JWT)
3. Authorizer → Cognito JWKS endpoint (cold start only)
4. Authorizer → API Gateway (Allow policy)
5. API Gateway → Lambda CRUD (event with httpMethod=POST, resource=/users)
6. Lambda CRUD → DynamoDB PutItem (generates uuid4, adds createdAt and updatedAt)
7. Lambda CRUD → API Gateway (201 + created user JSON)
8. API Gateway → Client (201 response)
```


------------------------------------------------------------------------tasks.md
# Tasks: Serverless Users Service

## Task 1: Infrastructure Foundation

- [ ] 1.1 Create the Terraform provider configuration in `infrastructure/`, with data sources for
        region and account ID
- [ ] 1.2 Define variables for resource naming prefix, Lambda runtime, timeout, and memory
- [ ] 1.3 Create DynamoDB table resource (PAY_PER_REQUEST, `userid` partition key)
- [ ] 1.4 Run `terraform init`, then `terraform plan` and `terraform apply` to create the table
- [ ] 1.5 Verify the table exists using the AWS CLI

## Task 2: Business Logic (CRUD Lambda)

- [ ] 2.1 Create the Lambda function source with route-based CRUD handler
        (GET/POST /users, GET/PUT/DELETE /users/{userid}), input validation, and JSON logging
- [ ] 2.2 Create an IAM role with DynamoDB access and X-Ray write permissions for the Lambda
- [ ] 2.3 Create the Terraform resources for packaging and deploying the Lambda (arm64, JSON
        log format, X-Ray active tracing, a log group with 30-day retention)
- [ ] 2.4 Run `terraform plan` and `terraform apply`, and verify the Lambda appears in AWS
- [ ] 2.5 Test the Lambda manually with a test event

## Task 3: API Gateway

- [ ] 3.1 Create REST API using OpenAPI 3.0 body with all five endpoints, each protected by
        IAM authorization (`AWS_IAM`) until the authorizer exists, plus CORS gateway
        responses for DEFAULT_4XX and DEFAULT_5XX
- [ ] 3.2 Add deployment, `prod` stage with X-Ray tracing, and Lambda invoke permission
- [ ] 3.3 Add JSON access logging, including the account-level API Gateway CloudWatch Logs role
- [ ] 3.4 Run `terraform plan` and `terraform apply`, and note the API endpoint URL
- [ ] 3.5 Test with `curl` without credentials (expect 403: unsigned requests are rejected)

## Task 4: Authentication

- [ ] 4.1 Create Cognito User Pool and Client
- [ ] 4.2 Create the Lambda authorizer function: verify the signature against Cognito JWKS,
        then issuer, expiry, `token_use` = `access`, and `client_id`
- [ ] 4.3 Create IAM role and Terraform resources for the authorizer Lambda (arm64, JSON log
        format), packaged with its dependencies in `build/`
- [ ] 4.4 Replace IAM authorization with the Lambda token authorizer security scheme on all
        five endpoints, and make sure the `prod` stage is redeployed
- [ ] 4.5 Run `terraform plan` and `terraform apply`, then confirm a request without a token
        returns 401

## Task 5: End-to-End Verification

- [ ] 5.1 Create a test user in Cognito and retrieve an access token
- [ ] 5.2 Call `GET /users` with the token (expect 200 and a list of users)
- [ ] 5.3 Call `POST /users` with a name and email (expect 201 and the created record)
- [ ] 5.4 Call `GET`, `PUT`, and `DELETE` on `/users/{userid}` (expect 200 each), then `GET`
        it again (expect 404)
- [ ] 5.5 Find these requests in the CRUD function's JSON logs and in the X-Ray traces

## Task 6: Unit Tests

- [ ] 6.1 Create test directory structure
- [ ] 6.2 Write unit tests for the CRUD Lambda using `moto` 5 (`mock_aws`), at least one per
        acceptance criterion in Requirement 1 that a unit test can check
- [ ] 6.3 Write unit tests for the authorizer with locally signed tokens: valid, expired,
        wrong client, ID token, other user pool, wrong signature
- [ ] 6.4 Run `python3.13 -m pytest tests/unit/` and verify all tests pass


------------------------------------------------------------------------
Resuming after a break

This module takes about 90 minutes. If you need to stop and come back later, run `/rename` to give your session a memorable name (e.g., `users-service-mvp`), then exit. When you return, run `claude --resume` to pick up from where you left off. Alternatively, start a fresh session and say:

`Read specs/users-service/tasks.md and continue implementing from where I left off. The checked boxes show what is already done.`

Claude Code will read the checked/unchecked boxes and pick up at the next incomplete task.
------------------------------------------------------------------TASK1
`specs/users-service/` dizinindeki teknik özellik dosyalarını (spec files) oku ve Users Service'i bu özelliklere uygun şekilde hayata geçir. `tasks.md` dosyasındaki görevleri sırasıyla yerine getirin. Her bir alt görevi tamamladıkça, `tasks.md` dosyasındaki ilgili onay kutusunu işaretleyin (`- [ ]` ifadesini `- [x]` olarak değiştirin). 1. Görev (altyapı temeli) ile başla ve bir sonraki görev grubuna geçmeden önce benden onay al.
------------------------------------------------------------------TASK 3
3. Görevi gerçekleştir: Beş uç noktanın (endpoint) tamamını içeren API Gateway REST API'sini oluştur, deploy et ve bana erişim URL'ni  ver. API, ilk dağıtımından itibaren yetkisiz trafiği reddetmeli; Lambda yetkilendiricisi (authorizer) 4. Göreve kadar mevcut olmayacağından, şimdilik beş yöntemin (method) tamamını IAM yetkilendirmesi (AWS_IAM) ile koruma altına al ve hiçbirini yetkilendirme türü "NONE" (yok) olacak şekilde deploy etme. Tamamladığın her bir alt görevi `tasks.md` dosyasında işaretle.
--------------------------------------------------Task 4
Görev 4'ü uygula: Cognito Kullanıcı Havuzunu, Lambda yetkilendiricisini oluştur ve API'yi güncelle. Tüm beş uç noktada IAM yetkilendirmesi yerine yetkilendirici(authorizer) kullanacak şekilde ayarla. Yetkilendirici(authorizer) yalnızca bu uygulama istemcisi için verilen erişim token'inini kabul etmeli (token_use ve client_id'yi kontrol et), token imzasını Cognito JWKS'ye karşı doğrulamalı ve her aşamadaki (arn:...:<api-id>/prod/*/*) yöntemi kapsayan bir politika döndürmelidir, çünkü API Gateway sonucu önbelleğe alır. Bağımlılıklarını src/ dizinine değil, build/ dizinine yükle. Üretim aşamasının yeniden deploy edildiginden emin ol, her şeyi deploy et ve tokensiz bir isteğin 401 döndürdüğünü doğrula. İlk kontrol 403 döndürürse, 30 saniye bekle ve bir sonuca varmadan önce tekrar kontrol et. Her alt görevi tamamladıkça tasks.md dosyasında işaretle.

Cognito Kullanıcı Havuzu, Lambda yetkilendiricisi ve güncellenmiş API Ağ Geçidi'nin başarıyla dağıtıldığını doğrula. Bana Cognito Kullanıcı Havuzu Kimliğini ve authorizer fonksiyon adını göster.

-----------------------------------------------------Task 5
5. Görevi tamamla: Cognito'da bir test kullanıcısı oluştur, bir erişim token'ı (ID token değil, access token) al ve tasks.md dosyasındaki API testlerini çalıştır. Ardından, bu istekleri CRUD işlevinin JSON günlüklerinde (loglarında) ve X-Ray izlerinde (trace'lerinde) bul. Test kullanıcısının e-posta adresini ve parolasını, sonraki adımlarda yeniden kullanılabilmeleri için proje kök dizinindeki .env.test dosyasına kaydedin. Her bir alt görevi tamamladıkça tasks.md dosyasında işaretle.
------------------------------------------------------Task 6
Görev 6'yı gerçekleştir: Her iki Lambda fonksiyonu için de birim testleri (unit tests) yazın. CRUD fonksiyonunu, `moto 5` (`mock_aws`) kullanarak test et; 1. Task'deki kabul kriterlerinin her biri için en az bir test senaryosu oluşturun. Yetkilendiriciyi (authorizer), yerel olarak imzaladığımız RSA anahtarları ve belirteçlerle (tokens) test et; böylece hiçbir test Cognito'ya çağrı yapmamış olur. Eğer her iki fonksiyonun dosyası da aynı modül ismine sahipse, bunları dosya yolları üzerinden yükleyin; böylece bir test dosyası diğer fonksiyonu içe aktarmamış (import etmemiş) olur. Test bağımlılıklarını `python3.13 -m pip install --user` komutuyla (sanal ortam kullanmadan) kur, ardından `python3.13 -m pytest tests/unit -v --cov=src` komutunu çalıştırarak sonuçları bana göster. Tamamladığın her bir alt görevi `tasks.md` dosyası üzerinde işaretle.

---------------------------------------------------------/workshop/.claude/skills/test/SKILL.md

---
name: test
description: Run the project's unit tests and fix any failures. Use after changing Lambda code or tests.
---

Run the unit test suite with `python3.13 -m pytest tests/unit/ -v`.

If any test fails, read the failure output and decide from the specs in `specs/` whether the code or the test is wrong. If the code is wrong, fix it and run the suite again, until every test passes. If you conclude that a test is wrong, stop and explain why before you change it, because each test encodes an acceptance criterion. Report the final result in one line.

-----------------------------------------------------------------------------------------------
Bu proje için Git'i yapılandır ve MVP'yi commit edin:
1. Eğer bu dizin henüz bir Git deposu değilse, `git init` komutunu çalıştırın.
2. `.terraform/`, `*.tfstate`, `*.tfstate.*`, `tfplan`, `build/` dizinlerini/dosyalarını, tüm `.zip` dosyalarını, `__pycache__/`, `.pytest_cache/`, `.coverage` ve `.env.test` dosyalarını hariç tutacak bir `.gitignore` dosyası oluşturun.
3. Git üzerinde kullanıcı adı ve e-posta adresi yapılandırılmamışsa, bana ne kullanmam gerektiğini sorun ve bunları yalnızca bu depo için ayarlayın.
4. `.claude/skills/` dahil olmak üzere proje dosyalarını hazırlayın (stage edin), MVP için açıklayıcı bir commit mesajı taslağı oluştur ve commit etmeden önce bana gösterin.

------------------------------------------------------------------------------------------------
!mkdir -p specs/customer-search
---------------------------------------------------------------------------------Task 7
-------------------------------------------------------specs/customer-search/requirements.md
# Requirements: Customer Search Feature

## Context

Extending the existing Users Service (MVP) to support searching for users by email
address. The existing DynamoDB table, Lambda function, and API Gateway are already deployed.

## User Stories

### Requirement 1: Search by Email

**User Story:** As an API consumer, I want to search for users by email address so that
I can find a specific user without knowing their `userid`.

#### Acceptance Criteria

1. WHEN a GET request is sent to `/users/search?email=<value>`, THE System SHALL return
   all user records whose `email` field matches the provided value
2. WHEN no users match the search query, THE System SHALL return an empty list with HTTP 200
3. WHEN the `email` query parameter is missing, THE System SHALL return HTTP 400
4. THE search endpoint SHALL require the same JWT authentication as all other endpoints
5. THE search SHALL use a DynamoDB GSI (not a full table scan) for efficiency

-------------------------------------------------------specs/customer-search/design.md
# Design: Customer Search Feature

## Changes to Existing Resources

### DynamoDB Table (modify `infrastructure/ddb.tf`)

Add a Global Secondary Index on the `email` attribute:

| Property | Value |
|----------|-------|
| Index name | `email-index` |
| Partition key | `email` (String) |
| Projection type | ALL |
| Billing | inherited from table (PAY_PER_REQUEST) |

**Note:** DynamoDB creates one GSI per table update, so add one index per apply. Adding
it keeps the existing data, and DynamoDB fills the new index from the items already in the
table before it turns ACTIVE.

### CRUD Lambda IAM Policy (modify the policy on the CRUD Lambda's role)

Allow `dynamodb:Query` on the index ARN, `<users table ARN>/index/email-index`. DynamoDB
authorizes a query against a GSI on the index ARN, not the table ARN, so the MVP's
table-only permissions deny the search.

### Lambda CRUD Function (modify `src/users/lambda_function.py`)

Add a new route handler for `GET /users/search`. API Gateway sends
`queryStringParameters` as `null` when the request has no query string, so the handler
falls back to an empty dictionary before reading `email`:

```python
if route_key == 'GET /users/search':
    email = (event.get('queryStringParameters') or {}).get('email')
    if not email:
        return response(400, {'message': 'email query parameter is required'})
    result = table.query(IndexName='email-index', KeyConditionExpression=Key('email').eq(email))
    return response(200, result['Items'])
```

### API Gateway (modify `infrastructure/api-gateway.tf`)

Add new path `/users/search` with GET method:

```hcl
"/users/search" = {
  get = {
    # Use the security scheme name your MVP defined for the Lambda authorizer
    security = [{ "lambdaTokenAuthorizer": [] }]
    x-amazon-apigateway-integration = {
      httpMethod = "POST"
      type       = "aws_proxy"
      uri        = aws_lambda_function.users.invoke_arn  # your CRUD function's invoke ARN
    }
  }
}
```

API Gateway matches a literal path segment such as `search` before a path variable such as
`{userid}`, whatever order the paths appear in the OpenAPI body. One side effect: a record
whose `userid` is literally `search` could no longer be read at `/users/{userid}`, which
cannot happen here because the function generates UUIDs.
------------------------------------------------------------specs/customer-search/tasks.md
# Tasks: Customer Search Feature

## Task 1: DynamoDB GSI

- [ ] 1.1 Update `infrastructure/ddb.tf` to add a GSI on the `email` attribute (index name: `email-index`)
- [ ] 1.2 Run `terraform apply` to add the GSI to the existing table
- [ ] 1.3 Verify the GSI appears in the DynamoDB console as ACTIVE

## Task 2: Search Handler

- [ ] 2.1 Update `src/users/lambda_function.py` to add the `GET /users/search` route
- [ ] 2.2 Add `boto3.dynamodb.conditions.Key` import for the query expression
- [ ] 2.3 Grant the CRUD Lambda's IAM role `dynamodb:Query` on the index ARN
        (`<users table ARN>/index/email-index`)
- [ ] 2.4 Run `terraform apply` to redeploy the Lambda and its updated policy
- [ ] 2.5 Test the search route directly with the AWS CLI (invoke the Lambda with a
        `GET /users/search` event)

## Task 3: API Gateway Update

- [ ] 3.1 Add `/users/search` GET endpoint to the OpenAPI body in `infrastructure/api-gateway.tf`
- [ ] 3.2 Run `terraform apply` to redeploy the API stage
- [ ] 3.3 Test `GET /users/search?email=test@example.com` with a JWT token

## Task 4: Verification

- [ ] 4.1 Create a user with a known email address via `POST /users`
- [ ] 4.2 Search for the user via `GET /users/search?email=<the email>`
- [ ] 4.3 Verify the response contains the created user
- [ ] 4.4 Search for a non-existent email and verify empty list response

## Task 5: Unit Tests

- [ ] 5.1 Add `email-index` GSI definition to the moto mock table in test fixtures
- [ ] 5.2 Write test for successful email search
- [ ] 5.3 Write test for missing email parameter (expect 400)
- [ ] 5.4 Write test for no matching results (expect 200 + empty list)
- [ ] 5.5 Run `python3.13 -m pytest tests/unit/` and verify all tests pass
----------------------------------------------------------------------- Task 7 prompt 
specs/customer-search/ dizinindeki teknik özellikleri incele ve mevcut kod tabanı üzerinde müşteri arama işlevini hayata geçir. tasks.md dosyasındaki görevleri sırasıyla yerine getirin ve her görev grubunu tamamladıktan sonra dağıtım (deployment) yap. API kontrolleri için .env.test dosyasında kayıtlı olan Cognito test kullanıcısını kullan. Tamamladığın her bir alt görevi tasks.md dosyasında işaretle.

Not:
The key difference from the MVP spec is scope. Your MVP spec defined a whole system from scratch, down to every component, resource, and connection. A feature spec is narrower. It builds on the existing codebase and describes only what changes.

A feature spec does not recreate the architecture or redefine existing resources. It adds a GSI, grants the CRUD Lambda permission to query it, modifies a Lambda handler, extends the API definition, and leaves everything else untouched.

-------------------------------------------------------------------------
Of Claude Code's hook types, `agent` can do the most, because its prompt can read and write files and run commands.

Claude Code also supports simpler hook types. A **`command`** hook runs a shell command, such as a linter or notification. A **`prompt`** hook evaluates a prompt with an LLM but without tool access, which is good for validation checks.

You configure hooks in `.claude/settings.json` (shared with the team) or `.claude/settings.local.json` (personal). Type `/hooks` in Claude Code to see all active hooks for your session.
--------------------------------------------------------------------------------
Key Takeaways
1. **You stay responsible for the code.** Claude Code wrote most of it. You reviewed its plans, read a summary of every `terraform plan`, and approved each change before it ran.
2. **Infrastructure can start as a conversation.** You described resources in plain language, refined the Terraform with follow-up prompts, and approved every infrastructure change yourself.
3. **Best practices arrive in context.** Claude Code explained its suggestions as it made them. You saw the reasoning behind each design decision while you built.
4. **Write down what later steps depend on.** In Option 1, the prompts named files, resources, and outputs up front. In Option 2, the specs pinned the behavior (endpoints, status codes, token rules) and left file names to Claude Code. Either way, you fixed what mattered and let Claude Code decide the rest.
5. **Security belongs in the first version.** The API rejected anonymous callers from its first deployment, and the IAM policies named only the actions the code needs. Tests proved the authorizer turns away a forged token before it guarded anything.
6. **Tests and specs give the AI something to check against.** They also give you something faster to review than the code itself.
7. **Your time moves to the interesting parts.** With less boilerplate to type, more of your time goes to business logic and architecture.

-----------------------------Kaynaklar
https://docs.anthropic.com/en/docs/claude-code/overview
https://catalog.workshops.aws/serverless-patterns/en-US

------------------------------------------------------------------secure-api-eks

