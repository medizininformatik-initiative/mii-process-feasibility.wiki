> [!NOTE]
> The feasibility process can either be connected to a FHIR store directly using the CQL query language or to a FLARE instance using the Structured Query language. Choose one by setting the evaluation strategy with the variable [DE_MEDIZININFORMATIK_INITIATIVE_FEASIBILITY_DSF_PROCESS_EVALUATION_STRATEGY](#de_medizininformatik_initiative_feasibility_dsf_process_evaluation_strategy) to `cql` or `structured-query`. 

## DIC Mandatory

### DE_MEDIZININFORMATIK_INITIATIVE_FEASIBILITY_DSF_PROCESS_CLIENT_FLARE_BASE_URL
- **Property:** de.medizininformatik_initiative.feasibility_dsf_process.client.flare.base_url
- **Required:** Yes
- **Processes:** medizininformatik-initiativede_feasibilityExecute
- **Description:** The base URL of the FLARE service if evaluation strategy is `structured-query`
- **Example:** `https://flare.example.org`


#### DE_MEDIZININFORMATIK_INITIATIVE_FEASIBILITY_DSF_PROCESS_CLIENT_STORE_BASE_URL
- **Property:** de.medizininformatik_initiative.feasibility_dsf_process.client.store.base_url
- **Required:** Yes
- **Processes:** medizininformatik-initiativede_feasibilityExecute
- **Description:** The base address of the server containing the FHIR data if evaluation strategy is `cql`
- **Example:** `http://foo.bar/fhir`


### DE_MEDIZININFORMATIK_INITIATIVE_FEASIBILITY_DSF_PROCESS_EVALUATION_STRATEGY
- **Property:** de.medizininformatik_initiative.feasibility_dsf_process.evaluation.strategy
- **Required:** Yes
- **Processes:** medizininformatik-initiativede_feasibilityExecute
- **Description:** The query language (`cql` or `structured-query`) in which feasibility queries are sent to the configured FHIR store
- **Example:** `structured-query`
- **Default:** `cql`


## DIC as needed

### DE_MEDIZININFORMATIK_INITIATIVE_FEASIBILITY_DSF_PROCESS_CLIENT_FLARE_TIMEOUT_CONNECT
- **Property:** de.medizininformatik_initiative.feasibility_dsf_process.client.flare.timeout.connect
- **Required:** No
- **Processes:** medizininformatik-initiativede_feasibilityExecute
- **Description:** The timeout in milliseconds for connecting to the FLARE service and waiting for a response
- **Default:** `300000`


### DE_MEDIZININFORMATIK_INITIATIVE_FEASIBILITY_DSF_PROCESS_CLIENT_STORE_AUTH_BASIC_PASSWORD or DE_MEDIZININFORMATIK_INITIATIVE_FEASIBILITY_DSF_PROCESS_CLIENT_STORE_AUTH_BASIC_PASSWORD_FILE
- **Property:** de.medizininformatik_initiative.feasibility_dsf_process.client.store.auth.basic.password
- **Required:** No
- **Processes:** medizininformatik-initiativede_feasibilityExecute
- **Description:** Basic authentication password, set if the server containing the FHIR data or the FLARE service requests authentication using basic auth


### DE_MEDIZININFORMATIK_INITIATIVE_FEASIBILITY_DSF_PROCESS_CLIENT_STORE_AUTH_BASIC_USERNAME
- **Property:** de.medizininformatik_initiative.feasibility_dsf_process.client.store.auth.basic.username
- **Required:** No
- **Processes:** medizininformatik-initiativede_feasibilityExecute
- **Description:** Basic authentication username, set if the server containing the FHIR data or the FLARE service requests authentication using basic auth


### DE_MEDIZININFORMATIK_INITIATIVE_FEASIBILITY_DSF_PROCESS_CLIENT_STORE_AUTH_BEARER_TOKEN
- **Property:** de.medizininformatik_initiative.feasibility_dsf_process.client.store.auth.bearer.token
- **Required:** No
- **Processes:** medizininformatik-initiativede_feasibilityExecute
- **Description:** Bearer token for authentication, set if the server containing the FHIR data or the FLARE service requests authentication using a bearer token


### DE_MEDIZININFORMATIK_INITIATIVE_FEASIBILITY_DSF_PROCESS_CLIENT_STORE_AUTH_OAUTH_CLIENT_ID
- **Property:** de.medizininformatik_initiative.feasibility_dsf_process.client.store.auth.oauth.client.id
- **Required:** No
- **Processes:** medizininformatik-initiativede_feasibilityExecute
- **Description:** OAuth2.0 client id, set if the server containing the FHIR data requests authentication using OAuth2.0


### DE_MEDIZININFORMATIK_INITIATIVE_FEASIBILITY_DSF_PROCESS_CLIENT_STORE_AUTH_OAUTH_CLIENT_PASSWORD or DE_MEDIZININFORMATIK_INITIATIVE_FEASIBILITY_DSF_PROCESS_CLIENT_STORE_AUTH_OAUTH_CLIENT_PASSWORD_FILE
- **Property:** de.medizininformatik_initiative.feasibility_dsf_process.client.store.auth.oauth.client.password
- **Required:** No
- **Processes:** medizininformatik-initiativede_feasibilityExecute
- **Description:** OAuth2.0 client secret, set if the server containing the FHIR data requests authentication using OAuth2.0


### DE_MEDIZININFORMATIK_INITIATIVE_FEASIBILITY_DSF_PROCESS_CLIENT_STORE_AUTH_OAUTH_ISSUER_URL
- **Property:** de.medizininformatik_initiative.feasibility_dsf_process.client.store.auth.oauth.issuer.url
- **Required:** No
- **Processes:** medizininformatik-initiativede_feasibilityExecute
- **Description:** OAuth2.0 issuer url, set if the server containing the FHIR data requests authentication using OAuth2.0
- **Example:** `https://auth.example.org/realms/dic-data`


### DE_MEDIZININFORMATIK_INITIATIVE_FEASIBILITY_DSF_PROCESS_CLIENT_STORE_AUTH_OAUTH_PROXY_HOST
- **Property:** de.medizininformatik_initiative.feasibility_dsf_process.client.store.auth.oauth.proxy.host
- **Required:** No
- **Processes:** medizininformatik-initiativede_feasibilityExecute
- **Description:** OAuth2.0 proxy host, set if the server containing the FHIR data requests authentication using OAuth2.0 which requires a proxy
- **Example:** `proxy.example.org`


### DE_MEDIZININFORMATIK_INITIATIVE_FEASIBILITY_DSF_PROCESS_CLIENT_STORE_AUTH_OAUTH_PROXY_PASSWORD or DE_MEDIZININFORMATIK_INITIATIVE_FEASIBILITY_DSF_PROCESS_CLIENT_STORE_AUTH_OAUTH_PROXY_PASSWORD_FILE
- **Property:** de.medizininformatik_initiative.feasibility_dsf_process.client.store.auth.oauth.proxy.password
- **Required:** No
- **Processes:** medizininformatik-initiativede_feasibilityExecute
- **Description:** OAuth2.0 proxy password, set if the server containing the FHIR data requests authentication using OAuth2.0 which requires a proxy with basic authentication


### DE_MEDIZININFORMATIK_INITIATIVE_FEASIBILITY_DSF_PROCESS_CLIENT_STORE_AUTH_OAUTH_PROXY_PORT
- **Property:** de.medizininformatik_initiative.feasibility_dsf_process.client.store.auth.oauth.proxy.port
- **Required:** No
- **Processes:** medizininformatik-initiativede_feasibilityExecute
- **Description:** OAuth2.0 proxy port, set if the server containing the FHIR data requests authentication using OAuth2.0 which requires a proxy
- **Example:** `8080`


### DE_MEDIZININFORMATIK_INITIATIVE_FEASIBILITY_DSF_PROCESS_CLIENT_STORE_AUTH_OAUTH_PROXY_USERNAME
- **Property:** de.medizininformatik_initiative.feasibility_dsf_process.client.store.auth.oauth.proxy.username
- **Required:** No
- **Processes:** medizininformatik-initiativede_feasibilityExecute
- **Description:** OAuth2.0 proxy username, set if the server containing the FHIR data requests authentication using OAuth2.0 which requires a proxy with basic authentication


### DE_MEDIZININFORMATIK_INITIATIVE_FEASIBILITY_DSF_PROCESS_CLIENT_STORE_KEY_STORE_PASSWORD
- **Property:** de.medizininformatik_initiative.feasibility_dsf_process.client.store.key_store_password
- **Required:** No
- **Processes:** medizininformatik-initiativede_feasibilityExecute
- **Description:** Password for the trust store containing a client certificate if needed to connect to the server containing the FHIR data or the FLARE service


### DE_MEDIZININFORMATIK_INITIATIVE_FEASIBILITY_DSF_PROCESS_CLIENT_STORE_KEY_STORE_PATH
- **Property:** de.medizininformatik_initiative.feasibility_dsf_process.client.store.key_store_path
- **Required:** No
- **Processes:** medizininformatik-initiativede_feasibilityExecute
- **Description:** File path to the key store containing a client certificate if needed to connect to the server containing the FHIR data or the FLARE service


### DE_MEDIZININFORMATIK_INITIATIVE_FEASIBILITY_DSF_PROCESS_CLIENT_STORE_PROXY_HOST
- **Property:** de.medizininformatik_initiative.feasibility_dsf_process.client.store.proxy.host
- **Required:** No
- **Processes:** medizininformatik-initiativede_feasibilityExecute
- **Description:** Proxy host, set if the server containing the FHIR data or the FLARE service can only be reached through a proxy
- **Example:** `proxy.example.com`


### DE_MEDIZININFORMATIK_INITIATIVE_FEASIBILITY_DSF_PROCESS_CLIENT_STORE_PROXY_PASSWORD or DE_MEDIZININFORMATIK_INITIATIVE_FEASIBILITY_DSF_PROCESS_CLIENT_STORE_PROXY_PASSWORD_FILE
- **Property:** de.medizininformatik_initiative.feasibility_dsf_process.client.store.proxy.password
- **Required:** No
- **Processes:** medizininformatik-initiativede_feasibilityExecute
- **Description:** Proxy password, set if the server containing the FHIR data or the FLARE service can only be reached through a proxy which requests authentication


### DE_MEDIZININFORMATIK_INITIATIVE_FEASIBILITY_DSF_PROCESS_CLIENT_STORE_PROXY_PORT
- **Property:** de.medizininformatik_initiative.feasibility_dsf_process.client.store.proxy.port
- **Required:** No
- **Processes:** medizininformatik-initiativede_feasibilityExecute
- **Description:** Proxy port, set if the server containing the FHIR data or the FLARE service can only be reached through a proxy
- **Example:** `8080`


### DE_MEDIZININFORMATIK_INITIATIVE_FEASIBILITY_DSF_PROCESS_CLIENT_STORE_PROXY_USERNAME
- **Property:** de.medizininformatik_initiative.feasibility_dsf_process.client.store.proxy.username
- **Required:** No
- **Processes:** medizininformatik-initiativede_feasibilityExecute
- **Description:** Proxy username, set if the server containing the FHIR data or the FLARE service can only be reached through a proxy which requests authentication


### DE_MEDIZININFORMATIK_INITIATIVE_FEASIBILITY_DSF_PROCESS_CLIENT_STORE_TIMEOUT_CONNECT
- **Property:** de.medizininformatik_initiative.feasibility_dsf_process.client.store.timeout.connect
- **Required:** No
- **Processes:** medizininformatik-initiativede_feasibilityExecute
- **Description:** Timeout in milliseconds for the store client to establish a connection to the server containing the FHIR data
- **Default:** `2000`


### DE_MEDIZININFORMATIK_INITIATIVE_FEASIBILITY_DSF_PROCESS_CLIENT_STORE_TIMEOUT_CONNECT_REQUEST
- **Property:** de.medizininformatik_initiative.feasibility_dsf_process.client.store.timeout.connect_request
- **Required:** No
- **Processes:** medizininformatik-initiativede_feasibilityExecute
- **Description:** Timeout in milliseconds for requesting a connection from the connection pool by the store client
- **Default:** `20000`


### DE_MEDIZININFORMATIK_INITIATIVE_FEASIBILITY_DSF_PROCESS_CLIENT_STORE_TIMEOUT_SOCKET
- **Property:** de.medizininformatik_initiative.feasibility_dsf_process.client.store.timeout.socket
- **Required:** No
- **Processes:** medizininformatik-initiativede_feasibilityExecute
- **Description:** Timeout in milliseconds the store client waits for a response from the server containing the FHIR data or the FLARE service 
- **Default:** `300000`


### DE_MEDIZININFORMATIK_INITIATIVE_FEASIBILITY_DSF_PROCESS_CLIENT_STORE_TRUST_STORE_PASSWORD
- **Property:** de.medizininformatik_initiative.feasibility_dsf_process.client.store.trust_store_password
- **Required:** No
- **Processes:** medizininformatik-initiativede_feasibilityExecute
- **Description:** Password for the trust store with one or more trusted root certificate to validate the server containing the FHIR data or the FLARE service certificate when connecting via https


### DE_MEDIZININFORMATIK_INITIATIVE_FEASIBILITY_DSF_PROCESS_CLIENT_STORE_TRUST_STORE_PATH
- **Property:** de.medizininformatik_initiative.feasibility_dsf_process.client.store.trust_store_path
- **Required:** No
- **Processes:** medizininformatik-initiativede_feasibilityExecute
- **Description:** File path to the trust store with one or more trusted root certificate to validate the server containing the FHIR data or the FLARE service certificate when connecting via https


### DE_MEDIZININFORMATIK_INITIATIVE_FEASIBILITY_DSF_PROCESS_EVALUATION_OBFUSCATE
- **Property:** de.medizininformatik_initiative.feasibility_dsf_process.evaluation.obfuscate
- **Required:** No
- **Processes:** medizininformatik-initiativede_feasibilityExecute
- **Description:** Whether the feasibility result should be obfuscated or not
- **Default:** `true`


### DE_MEDIZININFORMATIK_INITIATIVE_FEASIBILITY_DSF_PROCESS_EVALUATION_OBFUSCATION_EPSILON
- **Property:** de.medizininformatik_initiative.feasibility_dsf_process.evaluation.obfuscation.epsilon
- **Required:** No
- **Processes:** medizininformatik-initiativede_feasibilityExecute
- **Description:** The epsilon of the Laplace distribution function used for obfuscation
- **Default:** `0.5`


### DE_MEDIZININFORMATIK_INITIATIVE_FEASIBILITY_DSF_PROCESS_EVALUATION_OBFUSCATION_SENSITIVITY
- **Property:** de.medizininformatik_initiative.feasibility_dsf_process.evaluation.obfuscation.sensitivity
- **Required:** No
- **Processes:** medizininformatik-initiativede_feasibilityExecute
- **Description:** The sensitivity of the Laplace distribution function used for obfuscation
- **Default:** `1.0`


### DE_MEDIZININFORMATIK_INITIATIVE_FEASIBILITY_DSF_PROCESS_RATE_LIMIT_COUNT
- **Property:** de.medizininformatik_initiative.feasibility_dsf_process.rate.limit.count
- **Required:** No
- **Processes:** medizininformatik-initiativede_feasibilityExecute
- **Description:** The number of requests allowed in the given time interval
- **Default:** `999`


### DE_MEDIZININFORMATIK_INITIATIVE_FEASIBILITY_DSF_PROCESS_RATE_LIMIT_INTERVAL_DURATION
- **Property:** de.medizininformatik_initiative.feasibility_dsf_process.rate.limit.interval.duration
- **Required:** No
- **Processes:** medizininformatik-initiativede_feasibilityExecute
- **Description:** The time interval in which the rate limit count is applied given in ISO 8601 format
- **Default:** `PT1H`


## HRP Mandatory

There are no mandatory configuration parameters for the HRP.

## HRP as Needed

### DE_MEDIZININFORMATIK_INITIATIVE_FEASIBILITY_DSF_PROCESS_TASK_REQUEST_TIMEOUT
- **Property:** de.medizininformatik_initiative.feasibility_dsf_process.task.request.timeout
- **Required:** No
- **Processes:** medizininformatik-initiativede_feasibilityRequest
- **Description:** The maximum allowed time duration between creation of the initial request task for the HRP and the start of the request process after which the task execution is skipped, given in ISO 8601 format
- **Default:** `PT5M`
