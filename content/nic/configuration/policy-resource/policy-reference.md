---
title: Policy type reference
canonical: /nginx-ingress-controller/configuration/policy-resource/policy-reference/
weight: 600
toc: true
f5-content-type: reference
f5-product: NGINX Ingress Controller
f5-description: Reference for every Policy type supported by NGINX Ingress Controller, including fields, examples, and merging behavior.
f5-summary: >
  Field-by-field reference for every Policy type, including AccessControl, RateLimit, ConnectionLimit, APIKey, BasicAuth, JWT, IngressMTLS, EgressMTLS, ExternalAuth, OIDC, OIDCNative, Cache, CORS, WAF, and HSTS.
  Each section includes an example, a field table, and the merging behavior NGINX Ingress Controller uses when a resource references more than one policy of the same type.
f5-keywords: "nginx ingress controller, nic, policy resource, access control, rate limit, connection limit, limit_conn, api key, basic auth, jwt, ingressmtls, egressmtls, external auth, oidc, oidcnative, cache, cors, waf, hsts"
f5-audience: developer, operator
---

This reference describes the fields and merging behavior for each Policy type.

{{< call-out class="note" >}}

From version 5.7.0, NGINX Ingress Controller validates each referenced secret by its data keys. Use a standard `Opaque` Kubernetes secret that holds the keys each field below requires. You can reuse a secret that cert-manager, External Secrets Operator, or a GitOps pipeline already produces.

When a required key is absent, or when a certificate or key doesn't parse, NGINX Ingress Controller rejects the secret. Add the missing key, or fix the certificate or key, to clear the rejection.

{{< /call-out >}}

## AccessControl

The access control policy configures NGINX to deny or allow requests from clients with the specified IP addresses or subnets.

For example, the following policy allows access for clients from the subnet `10.0.0.0/8` and denies access for any other clients:

```yaml
accessControl:
  allow:
  - 10.0.0.0/8
```

In contrast, the following policy does the opposite. It denies access for clients from `10.0.0.0/8` and allows access for any other clients:

```yaml
accessControl:
  deny:
  - 10.0.0.0/8
```

{{< call-out class="note" >}}

This feature uses the NGINX [ngx_http_access_module](https://nginx.org/en/docs/http/ngx_http_access_module.html). The NGINX Ingress Controller access control policy supports either allow rules or deny rules, but not both, unlike the module itself.

{{< /call-out >}}

{{% table %}}

|Field | Description | Type | Required |
| ---| ---| ---| --- |
|``allow`` | Allows access for the specified networks or addresses. For example, ``192.168.1.1`` or ``10.1.1.0/16``. | ``[]string`` | No |
|``deny`` | Denies access for the specified networks or addresses. For example, ``192.168.1.1`` or ``10.1.1.0/16``. | ``[]string`` | No | \* an accessControl must include either `allow` or `deny`. |

{{% /table %}}

### AccessControl merging behavior

A VirtualServer or VirtualServerRoute can reference multiple access control policies. For example, this configuration references two policies, each with a configured allow list:

```yaml
policies:
- name: allow-policy-one
- name: allow-policy-two
```

When a resource references more than one access control policy, NGINX Ingress Controller merges the contents into a single allow list or a single deny list.

NGINX Ingress Controller doesn't support referencing both allow and deny policies together, as shown in the following example. If a resource references both allow and deny lists, NGINX Ingress Controller uses only the allow list policies.

```yaml
policies:
- name: deny-policy
- name: allow-policy-one
- name: allow-policy-two
```

## RateLimit

The rate limit policy configures NGINX to limit the processing rate of requests.

For example, the following policy limits all subsequent requests from a single IP address once the rate exceeds 10 requests per second:

```yaml
rateLimit:
  rate: 10r/s
  zoneSize: 10M
  key: ${binary_remote_addr}
```

{{< call-out class="note" >}}

This feature uses the NGINX [ngx_http_limit_req_module](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html).

{{< /call-out >}}

{{< call-out class="note" >}}

When you turn on the [zone sync feature]({{< ref "/nic/configuration/global-configuration/configmap-resource.md#zone-sync" >}}) with NGINX Plus, NGINX Ingress Controller synchronizes the rate limiting zone across all replicas in the cluster. This means all replicas know about requests that other replicas in the cluster have already rate limited.

{{< /call-out >}}

{{% table %}}

|Field | Description | Type | Required |
| ---| ---| ---| --- |
|``rate`` | The rate of requests permitted. The rate is specified in requests per second (r/s) or requests per minute (r/m). | ``string`` | Yes |
|``key`` | The key to which the rate limit is applied. Can contain text, variables, or a combination of them. Variables must be surrounded by ``${}``. For example: ``${binary_remote_addr}``. Accepted variables are ``$binary_remote_addr``, ``$request_uri``,``$request_method``, ``$url``, ``$http_``, ``$args``, ``$arg_``, ``$cookie_``, ``$jwt_claim_``. | ``string`` | Yes |
|``zoneSize`` | Size of the shared memory zone. Only positive values are allowed. Allowed suffixes are ``k`` or ``m``, if none are present ``k`` is assumed. | ``string`` | Yes |
|``delay`` | The delay parameter specifies a limit at which excessive requests become delayed. If not set all excessive requests are delayed. | ``int`` | No |
|``noDelay`` | Disables the delaying of excessive requests while requests are being limited. Overrides ``delay`` if both are set. | ``bool`` | No |
|``burst`` | Excessive requests are delayed until their number exceeds the ``burst`` size, in which case the request is terminated with an error. | ``int`` | No |
|``dryRun`` | Turns on dry run mode. In this mode, NGINX Ingress Controller doesn't apply the rate limit, but it accounts for the number of excessive requests as usual in the shared memory zone. | ``bool`` | No |
|``logLevel`` | Sets the desired logging level for cases when the server refuses to process requests due to rate exceeding, or delays request processing. Allowed values are ``info``, ``notice``, ``warn`` or ``error``. Default is ``error``. | ``string`` | No |
|``rejectCode`` | Sets the status code to return in response to rejected requests. Must fall into the range ``400..599``. Default is ``503``. | ``int`` | No |
|``scale`` | Keeps the rate limit constant by dividing the configured rate by the number of NGINX Ingress Controller pods currently serving traffic. This adjustment keeps the rate limit consistent, even as the number of pods fluctuates due to autoscaling. **This doesn't work correctly if requests from a client aren't distributed evenly across all Ingress Controller pods** (for example, with sticky sessions or long-lived TCP connections with many requests). In these cases, [zone sync]({{< ref "/nic/configuration/global-configuration/configmap-resource.md#zone-sync" >}}) gives better results. Turning on `zone-sync` suppresses this setting. | ``bool`` | No |
|``condition`` | Add a condition to a rate-limit policy. | [ratelimit.condition](#ratelimitcondition) | No |

{{% /table %}}

{{< call-out class="note" >}}

For each policy referenced in a VirtualServer or its VirtualServerRoutes, NGINX Ingress Controller generates a single rate limiting zone defined by the [`limit_req_zone`](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html#limit_req_zone) directive. If two VirtualServer resources reference the same policy, NGINX Ingress Controller generates two different rate limiting zones, one zone per VirtualServer.

{{< /call-out >}}

### RateLimit merging behavior

A VirtualServer or VirtualServerRoute can reference multiple rate limit policies. For example, this configuration references two policies:

```yaml
policies:
- name: rate-limit-policy-one
- name: rate-limit-policy-two
```

When a resource references more than one rate limit policy, NGINX Ingress Controller configures NGINX to use all referenced rate limits. When you define multiple policies, each additional policy inherits the `dryRun`, `logLevel`, and `rejectCode` parameters from the first policy referenced (`rate-limit-policy-one`, in the example above).

### RateLimit.Condition

RateLimit.Condition defines a condition for a rate limit policy. For example:

```yaml
condition:
  jwt:
    claim: user_details.level
    match: premium
  default: true
```

{{% table %}}

|Field | Description | Type | Required |
| ---| ---| ---| --- |
|``jwt`` | defines a JWT condition to rate limit against. | [ratelimit.condition.jwt](#ratelimitconditionjwt) | No |
|``variables`` | defines a Variable condition to rate limit against. | [ratelimit.condition.variables](#ratelimitconditionvariables) | No |
|``default`` | sets the rate limit in this policy to be the default if no conditions are met. In a group of policies with the same condition, only one policy can be the default. | ``bool`` | No |

{{% /table %}}

{{< call-out class="note" >}}

Conditions (`jwt` or `variables`) are optional, but each policy can only have one. If conditions are used and a request doesn't match any of them, NGINX Ingress Controller applies the `default` policy, if one is defined. Otherwise, if no `default` is set, the request isn't rate limited.

{{< /call-out >}}

Combine the rate limit policy with condition with one or more rate limit policies. For example, you can combine multiple rate limit policies that use [RateLimit.Condition.JWT](#ratelimitconditionjwt) to apply different tiers of rate limit based on the value of a JWT claim. For a practical example of tiered rate limiting by the value of a JWT claim, see the example in the [GitHub repository](https://github.com/nginx/kubernetes-ingress/tree/v{{< nic-version >}}/examples/custom-resources/rate-limit-tiered-jwt-claim/README.md).

### RateLimit.Condition.JWT

{{< call-out class="note" >}}

This feature is only available with NGINX Plus.

{{< /call-out >}}

RateLimit.Condition.JWT defines a condition for a rate limit by JWT claim. For example, the following condition applies a rate limit policy only to requests with a JWT claim `user_details.level` with a value `premium`:

```yaml
jwt:
  claim: user_details.level
  match: premium
```

The rate limit policy applies only to requests that contain a JWT with the specified claim and value. For example, the following JWT payload matches the JWT condition:

```json
{
  "user_details": {
    "level": "premium"
  },
  "sub": "client1"
}
```

{{% table %}}

|Field | Description | Type | Required |
| ---| ---| ---| --- |
|``claim`` | Claim is the JWT claim on which to apply the rate limit. Nested claims should be separated by ".". | ``string`` | Yes |
|``match`` | the value of the claim to match against. | ``string`` | Yes |

{{% /table %}}

### RateLimit.Condition.Variables

RateLimit.Condition.Variables defines a condition for a rate limit by NGINX variable. The following example defines a condition for a rate limit policy that applies only to requests with the request method with a value `GET`:

```yaml
variables:
  - name: $request_method
    match: GET
```

{{< call-out class="note" >}}

NGINX Ingress Controller currently supports only one variable at a time.

{{< /call-out >}}

{{% table %}}

|Field | Description | Type | Required |
| ---| ---| ---| --- |
|``name`` | the name of the NGINX variable on which to apply the rate limit. | ``string`` | Yes |
|``match`` | the value of the NGINX variable to match against.  Values prefixed with the `~` character denote the following is a [regular expression](https://nginx.org/en/docs/http/ngx_http_map_module.html#map).  | ``string`` | Yes |

{{% /table %}}

## ConnectionLimit

The connection limit policy caps the number of requests that NGINX processes at the same time for each value of a key. Use it to protect backends from slow clients, large uploads, and long downloads. It also protects backends from long-lived requests, such as WebSockets.

A connection limit differs from a [rate limit](#ratelimit). A rate limit controls how often requests arrive. A connection limit controls how many requests are in progress at once, so a long request holds its place until it finishes.

For example, the following policy allows each client IP address 10 requests in progress at the same time:

```yaml
connectionLimit:
  connections: 10
  key: ${binary_remote_addr}
  zoneSize: 10m
  rejectCode: 429
```

The policy works with both NGINX and NGINX Plus. You can reference it from VirtualServer, VirtualServerRoute, and Ingress resources, including mergeable Ingress resources.

{{< call-out class="note" >}}

This feature uses the NGINX [`ngx_http_limit_conn_module`](https://nginx.org/en/docs/http/ngx_http_limit_conn_module.html) module.

{{< /call-out >}}

{{% table %}}

|Field | Description | Type | Required |
| ---| ---| ---| --- |
|``connections`` | The maximum number of requests in progress at the same time for each value of the key. Must fall into the range ``1..65535``. | ``int`` | Yes |
|``key`` | The requests with the same key value share a counter. The key can contain text, variables, or a combination of them. Put each variable inside ``${}``. Accepted variables are ``${binary_remote_addr}``, ``${request_uri}``, ``${uri}``, ``${args}``, ``${request_method}``, and the ``${arg_<name>}``, ``${http_<name>}``, and ``${cookie_<name>}`` variables. The key can't contain whitespace, quotes, backslashes, or the characters ``#``, ``;``, ``{``, and ``}``. Default is ``${binary_remote_addr}``. | ``string`` | No |
|``zoneSize`` | The size of the shared memory zone that stores the counters. Specify a number of bytes, or a number with the suffix ``k``, ``K``, ``m``, or ``M``. The zone must be at least eight memory pages, for example ``32k`` with 4 KiB pages. Default is ``10m``. | ``string`` | No |
|``rejectCode`` | The status code to return in response to rejected requests. Must fall into the range ``400..599``. Default is ``503``. | ``int`` | No |
|``logLevel`` | The logging level for requests that NGINX rejects, or would reject in dry run mode. Allowed values are ``info``, ``notice``, ``warn``, or ``error``. Default is ``error``. | ``string`` | No |
|``dryRun`` | Turns on dry run mode. In this mode, NGINX counts and logs requests over the limit, but doesn't reject them. Default is ``false``. | ``bool`` | No |
|``scale`` | Divides ``connections`` by the number of NGINX Ingress Controller pods. The limit then approximates a limit for the whole cluster. The result is never less than 1. When the number of pods changes, NGINX Ingress Controller updates the limit. Default is ``false``. | ``bool`` | No |

{{% /table %}}

The GitHub repository has complete connection limit examples for each resource type:

- [VirtualServer](https://github.com/nginx/kubernetes-ingress/tree/v{{< nic-version >}}/examples/custom-resources/connection-limit)
- [Ingress](https://github.com/nginx/kubernetes-ingress/tree/v{{< nic-version >}}/examples/ingress-resources/connection-limit)
- [Mergeable Ingress](https://github.com/nginx/kubernetes-ingress/tree/v{{< nic-version >}}/examples/ingress-resources/connection-limit-mergeable)

### How NGINX counts requests

NGINX counts a request after it reads the request headers, and stops counting it when the request finishes. The count includes the time NGINX spends to receive the request body and to send the response. NGINX doesn't count idle keepalive connections. With HTTP/2 and HTTP/3, NGINX counts each request in progress on a connection separately. A low limit for each client can therefore reject the parallel requests of a browser.

Each NGINX Ingress Controller pod keeps its own counters. [Zone sync]({{< ref "/nic/configuration/global-configuration/configmap-resource.md#zone-sync" >}}) doesn't apply to connection limits. A key can therefore have up to `connections` requests in progress on every pod.

To approximate one limit for the whole cluster, set `scale` to `true`. The `scale` field works best with a fixed text key, which is the same for every request. With HTTP/2 or sticky sessions, the requests of one client go to one pod. A scaled limit for each client is then stricter than you expect.

When the shared memory zone is full, NGINX rejects requests with a new key value. Each counter for the default key needs about 64 bytes, so the default `10m` zone holds about 160,000 active client addresses.

{{< call-out class="note" >}}

If NGINX Ingress Controller runs behind a load balancer, NAT, or another proxy, `${binary_remote_addr}` holds the address of that device. All clients then share one counter. To count each client separately, use the [`proxy-protocol`]({{< ref "/nic/configuration/global-configuration/configmap-resource.md" >}}) ConfigMap key, or the `set-real-ip-from` and `real-ip-header` ConfigMap keys.

{{< /call-out >}}

### Which requests share a counter

NGINX Ingress Controller generates a separate shared memory zone for each policy and each resource that references the policy. All references from one resource share one counter for each policy:

- All routes of a VirtualServer and the VirtualServer `spec` share one counter for each policy.
- All hosts and paths of an Ingress share one counter for each policy.
- A VirtualServerRoute or a minion Ingress that references the same policy as its parent gets its own counter.
- A VirtualServerRoute without a host, which more than one VirtualServer can use, gets one counter for each VirtualServer.
- Two VirtualServer or Ingress resources that reference the same policy get two counters.

### ConnectionLimit on Ingress

Reference the policy from an Ingress through the `nginx.org/policies` annotation:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: cafe-ingress
  annotations:
    nginx.org/policies: connection-limit-policy
spec:
  ingressClassName: nginx
  rules:
  - host: cafe.example.com
    http:
      paths:
      - path: /coffee
        pathType: Prefix
        backend:
          service:
            name: coffee-svc
            port:
              number: 80
```

A policy on a standard Ingress or on a master Ingress applies to every host and path of the Ingress. A policy on a minion Ingress applies to the paths of that minion and replaces the master policy there. A minion without a connection limit policy uses the master policy.

### ConnectionLimit merging behavior

A VirtualServer, VirtualServerRoute, or Ingress can reference multiple connection limit policies. For example, this configuration references two policies:

```yaml
policies:
- name: connection-limit-per-client
- name: connection-limit-total
```

When a resource references more than one connection limit policy, NGINX applies all referenced limits. NGINX rejects a request that exceeds any one of the limits. All limits use the `dryRun`, `logLevel`, and `rejectCode` values of the first policy referenced, `connection-limit-per-client` in this example. If a later policy sets different values, NGINX Ingress Controller adds a warning to the resource.

A connection limit on a route, subroute, or minion Ingress replaces the connection limit on its parent. The limits don't add up. For example, a route with its own connection limit policy doesn't use the connection limit from the VirtualServer `spec`. The route also uses its own `dryRun`, `logLevel`, and `rejectCode` values.

cert-manager can add a path for the HTTP-01 challenge of the Automatic Certificate Management Environment (ACME) protocol. On that path, NGINX Ingress Controller runs the connection limit in dry run mode. A full counter therefore can't block certificate issuance.

## APIKey

The API Key auth policy configures NGINX to authorize client requests based on the presence of a valid API Key in a header or query parameter specified in the policy.

{{< call-out class="note" >}}

This feature uses the NGINX [ngx_http_auth_request_module](https://nginx.org/en/docs/http/ngx_http_auth_request_module.html) and [NGINX JavaScript (NJS)](https://nginx.org/en/docs/njs/).

{{< /call-out >}}

The policy stores API keys securely using SHA-256 hashing. When a client sends an API Key, NJS hashes it and compares it to the hashed API Key in the NGINX configuration.

If the hashed keys match, the NJS subrequest issues a 204 No Content response to the `auth_request` directive, indicating successful authorization. If the client doesn't provide an API Key in the specified header or query parameter, NGINX returns a 401 Unauthorized response. If the client presents an invalid key in the expected header or query parameter, NGINX returns a 403 Forbidden response and denies access.

You can use the [errorPages]({{< ref "/nic/configuration/virtualserver-and-virtualserverroute-resources.md#errorpage" >}}) property on a route to change the default behavior for 401 or 403 errors.

The policy requires at least one header or query parameter.

The policy below configures NGINX Ingress Controller to require the API Key `password` in the header "my-header".

```yaml
apiKey:
    suppliedIn:
      header:
      - "my-header"
    clientSecret: api-key-secret
```

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: api-key-secret
type: Opaque
data:
    client1: cGFzc3dvcmQ= # password
```

{{% table %}}

|Field | Description | Type | Required |
| ---| ---| ---| --- |
|``suppliedIn`` | `header` or `query`. | | Yes |
|``suppliedIn.header`` | An array of headers that the API Key may appear in. | ``string[]`` | No |
|``suppliedIn.query`` | An array of query params that the API Key may appear in. | ``string[]`` | No |
|``clientSecret`` | The name of the Kubernetes secret that stores the API keys. It must be in the same namespace as the Policy resource. Use a standard `Opaque` secret. Store each API key as a key-value pair, where each key is a unique clientID and each value is a unique base64-encoded API key. If the secret holds two or more keys and every key belongs to another secret format, such as `tls.crt` and `tls.key`, NGINX Ingress Controller rejects the secret. | ``string`` | Yes |

{{% /table %}}

{{< call-out class="important" >}}

An APIKey policy must include at least one of the `suppliedIn.header` or `suppliedIn.query` parameters. You can also include both.

{{< /call-out >}}

### APIKey merging behavior

A VirtualServer or VirtualServerRoute can be associated with only one API Key policy per route or subroute. You can replace an API Key policy from a higher level with a different policy defined on a more specific route.

For example, a VirtualServer can implement different API Key policies at various levels. In the following configuration, the server-wide `api-key-policy-server` applies to `/backend1` for authorization, because that route has no more specific policy. `/backend2` uses `api-key-policy-route`, defined at the route level.

```yaml
apiVersion: k8s.nginx.org/v1
kind: VirtualServer
metadata:
  name: virtual-server
spec:
  host: virtual-server.example.com
  policies:
  - name: api-key-policy-server
  upstreams:
  - name: backend2
    service: backend2-svc
    port: 80
  - name: backend1
    service: backend1-svc
    port: 80
  routes:
  - path: /backend1
    action:
      pass: backend1
  - path: /backend2
    action:
      pass: backend2
    policies:
      - name: api-key-policy-route
```

## BasicAuth

The basic auth policy configures NGINX to authenticate client requests using the [HTTP Basic authentication scheme](https://developer.mozilla.org/en-US/docs/Web/HTTP/Authentication).

For example, the following policy rejects all requests that don't include a valid username and password combination in the HTTP header `Authentication`:

```yaml
basicAuth:
  secret: htpasswd-secret
  realm: "My API"
```

{{< call-out class="note" >}}

This feature uses the NGINX [ngx_http_auth_basic_module](https://nginx.org/en/docs/http/ngx_http_auth_basic_module.html).

{{< /call-out >}}

{{% table %}}

|Field | Description | Type | Required |
| ---| ---| ---| --- |
|``secret`` | The name of the Kubernetes secret that stores the Htpasswd configuration. It must be in the same namespace as the Policy resource. Use a standard `Opaque` secret. Store the configuration under the key `htpasswd`. | ``string`` | Yes |
|``realm`` | The realm for the basic authentication. | ``string`` | No |

{{% /table %}}

### BasicAuth merging behavior

A VirtualServer or VirtualServerRoute can reference multiple basic auth policies, but NGINX Ingress Controller applies only the first one. It ignores every subsequent reference. For example, this configuration references two policies:

```yaml
policies:
- name: basic-auth-policy-one
- name: basic-auth-policy-two
```

In this example, NGINX Ingress Controller uses the configuration from the first policy reference, `basic-auth-policy-one`, and ignores `basic-auth-policy-two`.

## JWT using a local Kubernetes secret

{{< call-out class="note" >}}

This feature is only available with NGINX Plus.

{{< /call-out >}}

The JWT policy configures NGINX Plus to authenticate client requests using JSON Web Tokens.

The following example policy rejects all requests that don't include a valid JWT in the HTTP header `token`:

```yaml
jwt:
  secret: jwk-secret
  realm: "My API"
  token: $http_token
```

You can pass the JWT claims and JOSE headers to the upstream servers. For example:

```yaml
action:
  proxy:
    upstream: webapp
    requestHeaders:
      set:
      - name: user
        value: ${jwt_claim_user}
      - name: alg
        value: ${jwt_header_alg}
```

This example uses the `requestHeaders` of [Action.Proxy]({{< ref "/nic/configuration/virtualserver-and-virtualserverroute-resources.md#actionproxy" >}}) to set the values of two headers that NGINX passes to the upstream servers.

The value of the `${jwt_claim_user}` variable is the `user` claim of a JWT. For other claims, use `${jwt_claim_name}`, where `name` is the name of the claim. Nested claims and claims that include a period (`.`) aren't supported. Similarly, use `${jwt_header_name}`, where `name` is the name of a header. This example uses the `alg` header.

{{< call-out class="note" >}}

This feature uses the NGINX Plus [ngx_http_auth_jwt_module](https://nginx.org/en/docs/http/ngx_http_auth_jwt_module.html).

{{< /call-out >}}

{{% table %}}

|Field | Description | Type | Required |
| ---| ---| ---| --- |
|``secret`` | The name of the Kubernetes secret that stores the JWK. It must be in the same namespace as the Policy resource. Use a standard `Opaque` secret. Store the JWK under the key `jwk`. | ``string`` | Yes |
|``realm`` | The realm of the JWT. | ``string`` | Yes |
|``token`` | The token specifies a variable that contains the JSON Web Token. By default the JWT is passed in the ``Authorization`` header as a Bearer Token. JWT may be also passed as a cookie or a part of a query string, for example: ``$cookie_auth_token``. Accepted variables are ``$http_``, ``$arg_``, ``$cookie_``. | ``string`` | No |
|``authorization`` | Claim checks that a valid token must pass. For details, see [JWT claim authorization](#jwt-claim-authorization). | [jwt.authorization](#jwtauthorization) | No |

{{% /table %}}

### JWT merging behavior

A VirtualServer or VirtualServerRoute can reference multiple JWT policies, but NGINX Ingress Controller applies only the first one. It ignores every subsequent reference. For example, this configuration references two policies:

```yaml
policies:
- name: jwt-policy-one
- name: jwt-policy-two
```

In this example, NGINX Ingress Controller uses the configuration from the first policy reference, `jwt-policy-one`, and ignores `jwt-policy-two`.

## JWT using JWKS from a remote location

{{< call-out class="note" >}}

This feature is only available with NGINX Plus.

{{< /call-out >}}

The JWT policy configures NGINX Plus to authenticate client requests using JSON Web Tokens. You can import the JWKS keys for a JWT policy from a URL, such as a remote server or an identity provider, so you don't have to copy and update them on the Ingress Controller pod.

The following example policy rejects all requests that don't include a valid JWT in the HTTP header fetched from the identity provider:

```yaml
jwt:
  realm: MyProductAPI
  token: $http_token
  jwksURI: <URI_TO_REMOTE_SERVER_OR_IDP>
  keyCache: 1h
```

Replace `<URI_TO_REMOTE_SERVER_OR_IDP>` with the URI of your remote JWKS server or identity provider.

{{< call-out class="note" >}}

This feature uses the NGINX Plus directive [auth_jwt_key_request](https://nginx.org/en/docs/http/ngx_http_auth_jwt_module.html#auth_jwt_key_request), part of [ngx_http_auth_jwt_module](https://nginx.org/en/docs/http/ngx_http_auth_jwt_module.html).

{{< /call-out >}}

{{% table %}}

|Field | Description | Type | Required | Default |
| ---| ---| ---| --- | --- |
|``jwksURI`` | The remote URI where NGINX Ingress Controller sends the request to retrieve the JSON Web Key set.| ``string`` | Yes | -- |
|``keyCache`` | Turns on in-memory caching of JWKS (JSON Web Key Sets) obtained from the ``jwksURI`` and sets a valid time for expiration. | ``string`` | Yes | -- |
|``realm`` | The realm of the JWT. | ``string`` | Yes | -- |
|``token`` | The token specifies a variable that contains the JSON Web Token. By default the JWT is passed in the ``Authorization`` header as a Bearer Token. JWT may be also passed as a cookie or a part of a query string, for example: ``$cookie_auth_token``. Accepted variables are ``$http_``, ``$arg_``, ``$cookie_``. | ``string`` | No | -- |
|``sniEnabled`` | Turns on SNI (Server Name Indication) for the JWT policy. Use this when the remote server requires SNI to serve the correct certificate. | ``bool`` | No | `false` |
|``sniName`` | The SNI name to use when connecting to the remote server. If not set, NGINX Ingress Controller uses the hostname from the ``jwksURI``. | ``string`` | No | -- |
|``sslVerify`` | Turns on verification of the JWKS server SSL certificate. | ``bool`` | No | `false` |
|``sslVerifyDepth`` | Sets the verification depth in the JWKS server certificates chain. | ``int`` | No | `1` |
|``trustedCertSecret`` | The name of the Kubernetes secret that stores the CA certificate for JWKS server verification. It must be in the same namespace as the Policy resource. Use a standard `Opaque` secret. Store the certificate under the key `ca.crt`. | ``string`` | No | -- |
|``authorization`` | Claim checks that a valid token must pass. For details, see [JWT claim authorization](#jwt-claim-authorization). | [jwt.authorization](#jwtauthorization) | No | -- |

{{% /table %}}

{{< call-out class="note" >}}

NGINX Ingress Controller turns on content caching by default for each JWT policy, with a default time of 12 hours. This improves resiliency by letting NGINX Ingress Controller retrieve the JWKS (JSON Web Key Set) from the cache even after it expires.

{{< /call-out >}}

### JWT using JWKS merging behavior

This behavior is similar to using a local Kubernetes secret. A VirtualServer or VirtualServerRoute can reference multiple JWT policies, but NGINX Ingress Controller applies only the first one. It ignores every subsequent reference. For example, this configuration references two policies:

```yaml
policies:
- name: jwt-policy-one
- name: jwt-policy-two
```

In this example, NGINX Ingress Controller uses the configuration from the first policy reference, `jwt-policy-one`, and ignores `jwt-policy-two`.

## JWT claim authorization

{{< call-out class="note" >}}

This feature is only available with NGINX Plus.

{{< /call-out >}}

A JWT policy accepts every request that has a valid token. To also control which tokens get access, add `authorization` to the JWT policy. Authorization checks the claims in the token, such as its audience, scopes, or roles. NGINX Plus checks the claims only after it validates the token signature and expiry. Use `authorization` with a local Kubernetes secret or with a remote JSON Web Key Set (JWKS).

The following example policy has one rule. A request passes only when the token meets every check in that rule:

```yaml
jwt:
  realm: MyProductAPI
  token: $http_token
  jwksURI: <URI_TO_REMOTE_SERVER_OR_IDP>
  keyCache: 1h
  authorization:
    rules:
    - require: All
      claims:
      - name: aud
        match: Contains
        values: [account]
      - name: scope
        match: Contains
        values: [openid, profile]
        proxySetHeader: X-Token-Scope
      - name: realm_access.roles
        match: Contains
        values: [blocked]
        negate: true
```

Replace `<URI_TO_REMOTE_SERVER_OR_IDP>` with the URI of your remote JWKS server or identity provider.

This policy accepts a token when all of the following are true:

- The `aud` claim contains `account`.
- The `scope` claim contains `openid` or `profile`.
- The `realm_access.roles` claim exists and doesn't contain `blocked`.

NGINX also sends the value of the `scope` claim to the upstream in the `X-Token-Scope` header.

If a request has no token or an invalid token, NGINX returns `401`. If the token is valid but its claims fail the rules, NGINX returns `403`. To return `401` for failed claims instead, set `errorCode` to `401`.

{{< call-out class="note" >}}

This feature uses the NGINX Plus directives [`auth_jwt_claim_set`](https://nginx.org/en/docs/http/ngx_http_auth_jwt_module.html#auth_jwt_claim_set) and [`auth_jwt_require`](https://nginx.org/en/docs/http/ngx_http_auth_jwt_module.html#auth_jwt_require) from [`ngx_http_auth_jwt_module`](https://nginx.org/en/docs/http/ngx_http_auth_jwt_module.html).

{{< /call-out >}}

The GitHub repository for NGINX Ingress Controller has complete examples with test tokens:

- [JWT example](https://github.com/nginx/kubernetes-ingress/tree/v{{< nic-version >}}/examples/custom-resources/jwt/README.md)
- [JWKS example](https://github.com/nginx/kubernetes-ingress/tree/v{{< nic-version >}}/examples/custom-resources/jwks/README.md)

### JWT.Authorization

{{% table %}}

|Field | Description | Type | Required | Default |
| ---| ---| ---| --- | --- |
|``errorCode`` | The HTTP status code that NGINX returns when the claims fail the rules. Allowed values are `401` and `403`. Authentication failures always return `401`. | ``int`` | No | `403` |
|``require`` | Whether the token must pass `Any` rule or `All` rules. | ``string`` | No | `All` |
|``rules`` | The authorization rules. Set 1-16 rules. | [[]jwt.authorization.rule](#jwtauthorizationrule) | Yes | -- |

{{% /table %}}

### JWT.Authorization.Rule

A rule groups claim checks. By default, a token must pass all rules, but only one check in each rule. To require every check in a rule, set `require` to `All` in that rule.

{{% table %}}

|Field | Description | Type | Required | Default |
| ---| ---| ---| --- | --- |
|``require`` | Whether the token must pass `Any` check or `All` checks in the rule. | ``string`` | No | `Any` |
|``claims`` | The claim checks in the rule. Set 1-32 checks. You can check the same claim more than once with a different `match` or `negate`. | [[]jwt.authorization.rule.claim](#jwtauthorizationruleclaim) | Yes | -- |

{{% /table %}}

### JWT.Authorization.Rule.Claim

{{% table %}}

|Field | Description | Type | Required | Default |
| ---| ---| ---| --- | --- |
|``name`` | The name of the claim. For a nested claim, separate the parts of the name with a period (`.`), for example `realm_access.roles`. Each part of the name can contain only letters, digits, hyphens (`-`), and underscores (`_`). | ``string`` | Yes | -- |
|``match`` | How NGINX compares the claim to `values`. Allowed values are `Exact`, `Contains`, `Regex`, and `Present`. For details, see [How NGINX matches claims](#how-nginx-matches-claims). | ``string`` | No | `Exact` |
|``values`` | The values to compare the claim to. The check passes when the claim matches any value. Set 1-32 values. When `match` is `Present`, don't set `values`. For any other `match` type, `values` is required. | ``[]string`` | Conditional | -- |
|``negate`` | Whether to invert the check. For example, with `match: Contains`, the check passes when the claim exists and contains none of the values. | ``bool`` | No | `false` |
|``proxySetHeader`` | The name of the request header that NGINX uses to send the claim value to the upstream. Each header name can appear only once in a policy. | ``string`` | No | -- |

{{% /table %}}

### How NGINX matches claims

{{% table %}}

| `match` | Passes when | Passes with `negate: true` when |
| ---| ---| --- |
| `Exact` | The claim equals one of the values. The comparison is case-sensitive. | The claim exists and equals none of the values. |
| `Contains` | The claim contains one of the values. NGINX splits the claim on spaces and commas. With this split, `Contains` works for array claims such as `aud` and for space-separated claims such as `scope`. | The claim exists and contains none of the values. |
| `Regex` | The claim matches one of the values, which are Perl Compatible Regular Expressions (PCRE). The comparison is case-sensitive. | The claim exists and matches none of the values. |
| `Present` | The claim exists and isn't empty. | The claim is missing or empty. |

{{% /table %}}

When you write checks, note these behaviors:

- A missing claim fails every `Exact`, `Contains`, and `Regex` check, even with `negate: true`. Only `match: Present` with `negate: true` accepts a missing claim.
- NGINX treats an empty string (`""`) or an empty array (`[]`) as a missing claim.
- `Contains` also splits a claim that isn't an array. For example, the `name` claim `Admin User` contains `Admin`.
- A `Regex` value matches anywhere in the claim. To match the whole claim, start the value with `^` and end it with `$`.

The following rule accepts a token that has no `role` claim or that has a `role` claim other than `guest`:

```yaml
- require: Any
  claims:
  - name: role
    values: [guest]
    negate: true
  - name: role
    match: Present
    negate: true
```

### Forward claims to the upstream

Set `proxySetHeader` on a claim check to send the claim value to the upstream in a request header. This header replaces a header with the same name from the client. NGINX doesn't send the header when the claim is missing, or when the claim value contains a line break.

A route can set the same header in the `requestHeaders` of [Action.Proxy]({{< ref "/nic/configuration/virtualserver-and-virtualserverroute-resources.md#actionproxy" >}}). In that case, the route value takes precedence. NGINX Ingress Controller also sets some headers by default, such as `Host` and `X-Real-IP`. A policy header replaces a default header with the same name.

NGINX forwards the claim even if its check fails, as long as the token passes the policy. For example, with `require: Any`, a token can pass one rule and fail the rule that holds the forwarded claim. If your upstream relies on a forwarded claim, check that claim in a rule that every token must pass.

### Validation

The Kubernetes API rejects a policy that does any of the following:

- Sets `values` with `match: Present`, or sets no `values` for any other `match` type.
- Sets `proxySetHeader` with `match: Present` and `negate: true`. The claim is missing, so it has no value to forward.
- Uses a space or a comma in a `Contains` value.
- Uses `;`, `{`, `}`, `$`, `` ` ``, or a line break in an `Exact` or `Contains` value.
- Uses named captures or lookbehind in a `Regex` value.
- Sets `errorCode` to a value other than `401` or `403`.

NGINX Ingress Controller also rejects a policy that has an invalid regular expression, or a repeated header name or check. It also rejects claim names that produce the same NGINX variable, for example `tenant.tier` and `tenant_tier`, or `Role` and `role`. NGINX returns `500` for routes that reference a rejected policy.

You can't check a claim whose name contains a period, a slash, or a colon, such as `https://example.com/roles`. NGINX Ingress Controller reads each period as a separator between nested claims.

### JWT claim authorization merging behavior

A JWT policy on a route replaces the JWT policy in the VirtualServer `spec`, including its `authorization`. NGINX checks only the claims in the policy on the route. If that policy has no `authorization`, NGINX doesn't check claims for that route.

A resource can reference more than one JWT policy. As with other JWT policies, NGINX Ingress Controller applies only the first one.

## IngressMTLS

The IngressMTLS policy configures client certificate verification.

For example, the following policy verifies a client certificate using the CA certificate specified in `ingress-mtls-secret`:

```yaml
ingressMTLS:
  clientCertSecret: ingress-mtls-secret
  verifyClient: "on"
  verifyDepth: 1
```

Below is an example of `ingress-mtls-secret` as a standard `Opaque` secret:

```yaml
kind: Secret
metadata:
  name: ingress-mtls-secret
apiVersion: v1
type: Opaque
data:
  ca.crt: <BASE64_ENCODED_CERTIFICATE>
```

Replace `<BASE64_ENCODED_CERTIFICATE>` with your base64-encoded certificate.

A VirtualServer that references an IngressMTLS policy must:

- Turn on [TLS termination]({{< ref "/nic/configuration/virtualserver-and-virtualserverroute-resources.md#virtualservertls" >}}).
- Reference the policy in the VirtualServer [`spec`]({{< ref "/nic/configuration/virtualserver-and-virtualserverroute-resources.md#virtualserver-specification" >}}). You can't reference an IngressMTLS policy in a [`route`]({{< ref "/nic/configuration/virtualserver-and-virtualserverroute-resources.md#virtualserverroute" >}}) or in a VirtualServerRoute [`subroute`]({{< ref "/nic/configuration/virtualserver-and-virtualserverroute-resources.md#virtualserverroutesubroute" >}}).

A Kubernetes Ingress that references an IngressMTLS policy must:

- Turn on [TLS termination]({{< ref "/nic/configuration/ingress-resources/advanced-configuration-with-annotations.md#auth-and-ssltls" >}}).
- Reference the policy on the Ingress. For [mergeable Ingresses]({{< ref "/nic/configuration/ingress-resources/custom-annotations.md#custom-annotations-with-mergeable-ingress-resources" >}}), reference the policy on the master Ingress only. You can't reference an IngressMTLS policy on a minion Ingress.

If a resource doesn't meet these conditions, NGINX sends the `500` status code to clients.

You can pass the client certificate details, including the certificate, to the upstream servers. For example:

```yaml
action:
  proxy:
    upstream: webapp
    requestHeaders:
      set:
      - name: client-cert-subj-dn
        value: ${ssl_client_s_dn} # subject DN
      - name: client-cert
        value: ${ssl_client_escaped_cert} # client certificate in the PEM format (urlencoded)
```

This example uses the `requestHeaders` of [Action.Proxy]({{< ref "/nic/configuration/virtualserver-and-virtualserverroute-resources.md#actionproxy" >}}) to set the values of the two headers that NGINX passes to the upstream servers. See the [list of embedded variables](https://nginx.org/en/docs/http/ngx_http_ssl_module.html#variables) that `ngx_http_ssl_module` supports, which you can use to pass the client certificate details.

{{< call-out class="note" >}}

This feature uses the NGINX [ngx_http_ssl_module](https://nginx.org/en/docs/http/ngx_http_ssl_module.html).

{{< /call-out >}}

### Configure a certificate revocation list

The IngressMTLS policy supports configuring a certificate revocation list (CRL) for your policy, in one of two ways.

{{< call-out class="note" >}}

You can use only one of these configuration options at a time.

{{< /call-out >}}

1. Add the `ca.crl` field to the secret. The field accepts a base64-encoded certificate revocation list.

   Example:

   ```yaml
   kind: Secret
   metadata:
     name: ingress-mtls-secret
   apiVersion: v1
   type: Opaque
   data:
     ca.crt: <BASE64_ENCODED_CERTIFICATE>
     ca.crl: <BASE64_ENCODED_CRL>
   ```

   Replace `<BASE64_ENCODED_CRL>` with your base64-encoded certificate revocation list (CRL).

2. Add the `crlFileName` field to your IngressMTLS policy spec with the name of the CRL file.

   {{< call-out class="note" >}}

   Use this configuration option only when your CRL is larger than 1 MiB. Otherwise, add the `ca.crl` key to the secret to manage your CRL.

   {{< /call-out >}}

   Example:

   ```yaml
   apiVersion: k8s.nginx.org/v1
   kind: Policy
   metadata:
     name: ingress-mtls-policy
   spec:
   ingressMTLS:
       clientCertSecret: ingress-mtls-secret
       crlFileName: webapp.crl
       verifyClient: "on"
       verifyDepth: 1
   ```

{{< call-out class="important" >}}

When you configure a CRL with the `ingressMTLS.crlFileName` field, keep this additional context in mind:

- NGINX Ingress Controller expects the CRL, in this case `webapp.crl`, to be in `/etc/nginx/secrets`. Add a volume mount to the NGINX Ingress Controller deployment to add your CRL to `/etc/nginx/secrets`.
- When you update the content of your CRL, for example after you revoke a new certificate, NGINX needs to reload to pick up the latest changes. Depending on your environment, this may require you to update the name of your CRL and apply this update to your `ingress-mtls.yaml` policy so NGINX picks up the latest CRL.

See the Kubernetes documentation on [volumes](https://kubernetes.io/docs/concepts/storage/volumes/) to find the best implementation for your environment.

{{< /call-out >}}

{{% table %}}

|Field | Description | Type | Required |
| ---| ---| ---| --- |
|``clientCertSecret`` | The name of the Kubernetes secret that stores the CA certificate. It must be in the same namespace as the Policy resource. Use a standard `Opaque` secret. Store the certificate under the key `ca.crt`. | ``string`` | Yes |
|``verifyClient`` | Verification for the client. Possible values are ``"on"``, ``"off"``, ``"optional"``, ``"optional_no_ca"``. The default is ``"on"``. | ``string`` | No |
|``verifyDepth`` | Sets the verification depth in the client certificates chain. The default is ``1``. | ``int`` | No |
|``crlFileName`` | The file name of the Certificate Revocation List. NGINX Ingress Controller looks for this file in `/etc/nginx/secrets`. | ``string`` | No |

{{% /table %}}

### IngressMTLS merging behavior

A VirtualServer or an Ingress can reference only a single IngressMTLS policy, and NGINX Ingress Controller ignores every subsequent reference. For example, this configuration references two policies:

```yaml
policies:
- name: ingress-mtls-policy-one
- name: ingress-mtls-policy-two
```

In this example, NGINX Ingress Controller uses the configuration from the first policy reference, `ingress-mtls-policy-one`, and ignores `ingress-mtls-policy-two`.

## EgressMTLS

The EgressMTLS policy configures upstream authentication and certificate verification.

For example, the following policy uses `egress-mtls-secret` to authenticate with the upstream application and `egress-trusted-ca-secret` to verify the certificate of the application:

```yaml
egressMTLS:
  tlsSecret: egress-mtls-secret
  trustedCertSecret: egress-trusted-ca-secret
  verifyServer: on
  verifyDepth: 2
```

{{< call-out class="note" >}}

This feature uses the NGINX [ngx_http_proxy_module](https://nginx.org/en/docs/http/ngx_http_proxy_module.html).

{{< /call-out >}}

{{% table %}}

|Field | Description | Type | Required |
| ---| ---| ---| --- |
|``tlsSecret`` | The name of the Kubernetes secret that stores the TLS certificate and key. It must be in the same namespace as the Policy resource. Store the certificate under the key `tls.crt` and the private key under `tls.key`. Use a `kubernetes.io/tls` secret, so that Kubernetes checks for both keys when you create it. A standard `Opaque` secret with the same keys also works. If either key is absent, or the certificate and key don't form a valid pair, NGINX Ingress Controller rejects the secret. | ``string`` | No |
|``trustedCertSecret`` | The name of the Kubernetes secret that stores the CA certificate. It must be in the same namespace as the Policy resource. Use a standard `Opaque` secret. Store the certificate under the key `ca.crt`. | ``string`` | No |
|``verifyServer`` | Turns on verification of the upstream HTTPS server certificate. | ``bool`` | No |
|``verifyDepth`` | Sets the verification depth in the proxied HTTPS server certificates chain. The default is ``1``. | ``int`` | No |
|``sessionReuse`` | Turns on reuse of SSL sessions to the upstreams. The default is ``true``. | ``bool`` | No |
|``serverName`` | Turns on passing of the server name through the ``Server Name Indication`` extension. | ``bool`` | No |
|``sslName`` | Lets you override the server name used to verify the certificate of the upstream HTTPS server. | ``string`` | No |
|``ciphers`` | Specifies the enabled ciphers for requests to an upstream HTTPS server. The default is ``DEFAULT``. | ``string`` | No |
|``protocols`` | Specifies the protocols for requests to an upstream HTTPS server. Accepted values are ``SSLv2``, ``SSLv3``, ``TLSv1``, ``TLSv1.1``, ``TLSv1.2``, and ``TLSv1.3`` (case-insensitive). The default is ``TLSv1 TLSv1.1 TLSv1.2``. | ``string`` | No |

{{% /table %}}

### EgressMTLS merging behavior

A VirtualServer or VirtualServerRoute can reference multiple EgressMTLS policies, but NGINX Ingress Controller applies only the first one. It ignores every subsequent reference. For example, this configuration references two policies:

```yaml
policies:
- name: egress-mtls-policy-one
- name: egress-mtls-policy-two
```

In this example, NGINX Ingress Controller uses the configuration from the first policy reference, `egress-mtls-policy-one`, and ignores `egress-mtls-policy-two`.

## ExternalAuth

The ExternalAuth policy configures NGINX to authenticate client requests using an external authentication server. You can use this policy with services such as [oauth2-proxy](https://oauth2-proxy.github.io/oauth2-proxy/) or any custom authentication service that supports the `auth_request` pattern.

When a client sends a request, NGINX makes an internal subrequest to the external authentication service. If the service returns a `2xx` response, NGINX forwards the original request to the upstream. If it returns `401` or `403`, NGINX denies access. If you configure `authSigninURI`, NGINX redirects unauthenticated clients to a sign-in page.

For example, the following policy configures external authentication using an HTTP Basic Auth backend service:

```yaml
externalAuth:
  authURI: "/auth"
  authServiceName: "default/basic-auth-svc"
```

The following policy uses OAuth2 Proxy with a sign-in redirect:

```yaml
externalAuth:
  authURI: "/oauth2/auth"
  authSigninURI: "/oauth2/signin"
  authServiceName: "default/oauth2-proxy-svc"
  sslEnabled: true
  sslVerify: true
  sslVerifyDepth: 2
  sniName: "external-auth-tls"
  trustedCertSecret: "external-auth-ca-secret"
```

An example ExternalAuth policy for VirtualServer resources is available in the GitHub repository for [basic auth](https://github.com/nginx/kubernetes-ingress/blob/v{{< nic-version >}}/examples/custom-resources/external-auth) and [OAuth2 with basic auth](https://github.com/nginx/kubernetes-ingress/blob/v{{< nic-version >}}/examples/custom-resources/external-auth-oauth2). Examples for Ingress resources are also available for [basic auth](https://github.com/nginx/kubernetes-ingress/blob/v{{< nic-version >}}/examples/ingress-resources/external-auth) and [OAuth2 with basic auth using mergeable Ingresses](https://github.com/nginx/kubernetes-ingress/blob/v{{< nic-version >}}/examples/ingress-resources/external-auth-mergeable).

{{% table %}}

|Field | Description | Type | Required |
| ---| ---| ---| --- |
|``authURI`` | The URI of the external authentication server. NGINX sends an internal subrequest to this URI to verify the client. Must start with ``/``. For example, ``/auth`` or ``/oauth2/auth``. | ``string`` | Yes |
|``authServiceName`` | The name of the Kubernetes service for the external authentication server. Can include an optional namespace prefix in the format ``<NAMESPACE>/<SERVICE>``. For example, ``basic-auth-svc`` or ``auth-namespace/auth-service``. If no namespace is specified, the namespace of the Policy resource is used. | ``string`` | Yes |
|``authServicePorts`` | The ports of the Kubernetes service to which authentication requests are sent. If not specified, the first port from the service definition is used. | ``[]int`` | No |
|``authSigninURI`` | The URI to redirect unauthenticated clients to for sign-in. Used when the external authentication server requires redirection, such as with OAuth2 Proxy. Must start with ``/``. For example, ``/oauth2/signin``. | ``string`` | No |
|``authSnippets`` | Custom NGINX configuration snippets to add to the external authentication location block. For example, you can add extra headers or parameters for the ``auth_request`` module. The content must be valid NGINX configuration. Requires the [``-enable-snippets``]({{< ref "/nic/configuration/global-configuration/command-line-arguments.md#cmdoption-enable-snippets" >}}) command-line argument. | ``string`` | No |
|``authSigninRedirectBasePath`` | The base path for the NGINX location block that handles sign-in redirect requests from the external authentication server. For example, OAuth2 Proxy expects ``/oauth2``. Defaults to ``/oauth2`` if not specified. | ``string`` | No |
|``sslEnabled`` | Turns on HTTPS when proxying requests to the external authentication server. The default is ``false``. | ``bool`` | No |
|``sslVerify`` | Turns on verification of the external authentication server's SSL certificate. The default is ``false``. | ``bool`` | No |
|``sslVerifyDepth`` | Sets the verification depth in the external authentication server certificates chain. The default is ``1``. | ``int`` | No |
|``trustedCertSecret`` | The name of the Kubernetes secret that stores the CA certificate for external authentication server certificate verification. Can include an optional namespace prefix as ``<namespace>/<secret>``. Use a standard `Opaque` secret. Store the certificate under the key `ca.crt`. | ``string`` | No |
|``sniName`` | The server name used for SNI and certificate verification when connecting to the external authentication server over TLS. If not specified, defaults to ``<service-name>.<namespace>.svc`` derived from ``authServiceName``. | ``string`` | No |
|``authResponseHeaders`` | Headers from the external authentication server's response to pass to the backend after a `2xx` response. Up to 32 names. Each name uses only letters, digits, and hyphens, has at most 46 characters, and is unique, ignoring case. Can't include `Host`, `Connection`, `Proxy-Connection`, `Content-Length`, `Transfer-Encoding`, `TE`, `Keep-Alive`, `Expect`, `Upgrade`, `X-Real-IP`, `X-Forwarded-For`, `X-Forwarded-Host`, `X-Forwarded-Port`, or `X-Forwarded-Proto`. See [Pass auth response headers to the backend](#pass-auth-response-headers-to-the-backend). | ``[]string`` | No |

{{% /table %}}

### Pass auth response headers to the backend

Use `authResponseHeaders` to pass client details, such as the user name or email, from the authentication server to the backend. You don't need snippets. It's the equivalent of the ingress-nginx `nginx.ingress.kubernetes.io/auth-response-headers` annotation.

This policy passes the user name and email that OAuth2 Proxy returns when you set `set_xauthrequest = true`:

```yaml
externalAuth:
  authURI: "/oauth2/auth"
  authServiceName: "default/oauth2-proxy-svc"
  authResponseHeaders:
  - X-Auth-Request-User
  - X-Auth-Request-Email
```

Each listed header works as follows:

- If the server returns the header, its value replaces the value from the client.
- If the server doesn't return the header, NGINX removes it.
- If the server returns the header more than once, NGINX joins the values with commas.
- If a VirtualServer or VirtualServerRoute `requestHeaders.set`, or an Ingress `nginx.org/proxy-set-headers` annotation, also sets the header, NGINX Ingress Controller drops that entry. It reports a warning on the resource.

{{< call-out class="warning" >}}

Don't use snippets to set `underscores_in_headers on` or `ignore_invalid_headers off` when you use `authResponseHeaders`. Either directive lets a client send a header with underscores in its name, such as `TENANT_ID`, to the backend. Header names in `authResponseHeaders` can't contain underscores, so NGINX doesn't replace or remove these headers. Many backends treat `TENANT_ID` and `Tenant-ID` as the same header. The backend can then trust the client's value instead of the authentication server's value.

{{< /call-out >}}

These rules apply only to routes where the policy's authentication request runs. On the following routes, a spec-level or master policy doesn't run. NGINX passes client values of that policy's headers to the backend unchanged:

- A VirtualServer or VirtualServerRoute route with its own ExternalAuth policy. NGINX handles only the headers that the route's policy lists.
- A VirtualServer or VirtualServerRoute route with an APIKey policy.
- A mergeable Ingress minion with its own ExternalAuth policy that uses a different authentication service than the master. NGINX handles only the headers that the minion's policy lists.

### ExternalAuth merging behavior

A VirtualServer, VirtualServerRoute, Ingress, or mergeable Ingress can reference only one ExternalAuth policy per route, and NGINX Ingress Controller ignores every subsequent reference. This means you can't combine different types of external authentication on the same route. For example, you can't apply both an OAuth2 policy and a basic auth policy to the same route.

```yaml
policies:
- name: external-auth-policy-one
- name: external-auth-policy-two
```

NGINX Ingress Controller uses the configuration from the first policy reference, `external-auth-policy-one`, and ignores `external-auth-policy-two`. To use different authentication methods on different routes, apply each ExternalAuth policy to its own route.

### OAuth2 sign-in redirect location

When you configure `authSigninURI`, NGINX Ingress Controller generates an internal location block to handle sign-in redirects, based on `authSigninRedirectBasePath`, which defaults to `/oauth2`. Because NGINX location blocks are defined at the server level, only one sign-in redirect location can exist per host. If multiple routes on the same VirtualServer, VirtualServerRoute, Ingress, or mergeable Ingress host reference ExternalAuth policies with `authSigninURI`, NGINX Ingress Controller uses the sign-in redirect configuration from the first policy it processes. All routes that use `authSigninURI` share that single redirect location.

This means all routes on the same host that require OAuth2 sign-in must use the same OAuth2 Proxy backend for the redirect flow. If you need different OAuth2 providers for different routes, use separate hosts.

## OIDC

{{< call-out class="tip" >}}

This feature is turned off by default. To turn it on, set the [enable-oidc]({{< ref "/nic/configuration/global-configuration/command-line-arguments.md#cmdoption-enable-oidc" >}}) command-line argument of NGINX Ingress Controller.

{{< /call-out >}}

The OIDC policy configures NGINX Plus as a relying party for OpenID Connect authentication.

For example, the following policy uses the client ID `nginx-plus` and the client secret `oidc-secret` to authenticate with the OpenID Connect provider `https://idp.example.com`:

```yaml
spec:
  oidc:
    clientID: nginx-plus
    clientSecret: oidc-secret
    authEndpoint: https://idp.example.com/openid-connect/auth
    tokenEndpoint: https://idp.example.com/openid-connect/token
    jwksURI: https://idp.example.com/openid-connect/certs
    endSessionEndpoint: https://idp.example.com/openid-connect/logout
    postLogoutRedirectURI: /
    accessTokenEnable: true
    pkceEnable: false
```

NGINX Plus passes the ID of an authenticated user to the backend in the HTTP header `username`.

{{< call-out class="note" >}}

This feature uses the [reference implementation](https://github.com/nginxinc/nginx-openid-connect/) of NGINX Plus as a relying party for OpenID Connect authentication.

{{< /call-out >}}

### Prerequisites

To use OIDC, turn on [zone synchronization]({{< ref "/nginx/admin-guide/high-availability/zone_sync.md" >}}). If you don't set up zone synchronization, NGINX Plus fails to reload.

You also need to configure a resolver, which NGINX Plus uses to resolve the IDP authorization endpoint. You can find an example configuration [in the GitHub repository](https://github.com/nginx/kubernetes-ingress/blob/v{{< nic-version >}}/examples/custom-resources/oidc#step-7---configure-nginx-plus-zone-synchronization-and-resolver).

{{< call-out class="warning" >}}

The configuration in the example doesn't turn on TLS, so synchronization between replicas happens in clear text. This can expose tokens.

{{< /call-out >}}

### Limitations

The OIDC policy defines a few internal locations that you can't customize: `/_jwks_uri`, `/_token`, `/_refresh`, `/_id_token_validation`, `/logout`. In addition, `/_codexch` is the default value for the redirect URI, and `/_logout` is the default value for the post logout redirect URI. You can customize both. Specifying one of these locations as a route in the VirtualServer or VirtualServerRoute causes a collision, and NGINX Plus fails to reload.

{{% table %}}

|Field | Description | Type | Required |
| ---| ---| ---| --- |
|``clientID`` | The client ID provided by your OpenID Connect provider. | ``string`` | Yes |
|``clientSecret`` | The name of the Kubernetes secret that stores the client secret provided by your OpenID Connect provider. It must be in the same namespace as the Policy resource. Use a standard `Opaque` secret. Store the client secret under the key `client-secret`. If you turn on PKCE, don't configure this field. | ``string`` | Yes |
|``authEndpoint`` | URL for the authorization endpoint provided by your OpenID Connect provider. | ``string`` | Yes |
|``authExtraArgs`` | A list of extra URL arguments to pass to the authorization endpoint provided by your OpenID Connect provider. Arguments must be URL encoded, multiple arguments may be included in the list, for example ``[ arg1=value1, arg2=value2 ]`` | ``string[]`` | No |
|``tokenEndpoint`` | URL for the token endpoint provided by your OpenID Connect provider. | ``string`` | Yes |
|``endSessionEndpoint`` | URL provided by your OpenID Connect provider to request the end user be logged out. | ``string`` | No |
|``jwksURI`` | URL for the JSON Web Key Set (JWK) document provided by your OpenID Connect provider. | ``string`` | Yes |
|``scope`` | List of OpenID Connect scopes. The scope ``openid`` always needs to be present and others can be added concatenating them with a ``+`` sign, for example ``openid+profile+email``, ``openid+email+userDefinedScope``. The default is ``openid``. | ``string`` | No |
|``redirectURI`` | Lets you override the default redirect URI. The default is ``/_codexch``. | ``string`` | No |
|``postLogoutRedirectURI`` | URI to redirect to after the logout has been performed. Requires ``endSessionEndpoint``. The default is ``/_logout``. | ``string`` | No |
|``zoneSyncLeeway`` | Specifies the maximum timeout in milliseconds for synchronizing ID/access tokens and shared values between Ingress Controller pods. The default is ``200``. | ``int`` | No |
|``accessTokenEnable`` | Option of whether Bearer token is used to authorize NGINX to access protected backend. | ``boolean`` | No |
|``pkceEnable`` | Turns on Proof Key for Code Exchange. The OpenID client needs to be in public mode. `clientSecret` is not used in this mode. | ``boolean`` | No |
|``sslVerify`` | Use this option to turn on TLS verification when calls are made to the IDP endpoints. | ``boolean`` | No |
|``verifyDepth`` | Sets the verification depth in the proxied HTTPS server certificates chain. The default is ``1``. | ``int`` | No |
|``trustedCertSecret`` | The name of the Kubernetes secret that stores the CA certificate. It must be in the same namespace as the Policy resource. Use a standard `Opaque` secret. Store the certificate under the key `ca.crt`. | ``string`` | No |

{{% /table %}}

{{< call-out class="note" >}}

Only one OIDC policy can be referenced in a VirtualServer and its VirtualServerRoutes. However, you can still apply the same policy to different routes in the VirtualServer and VirtualServerRoutes.

{{< /call-out >}}

### OIDC merging behavior

A VirtualServer or VirtualServerRoute can reference only a single OIDC policy, and NGINX Ingress Controller ignores every subsequent reference. For example, this configuration references two policies:

```yaml
policies:
- name: oidc-policy-one
- name: oidc-policy-two
```

In this example, NGINX Ingress Controller uses the configuration from the first policy reference, `oidc-policy-one`, and ignores `oidc-policy-two`.

## OIDCNative

{{< call-out class="note" >}}

This feature is only available with NGINX Plus and requires the [enable-oidc]({{< ref "/nic/configuration/global-configuration/command-line-arguments.md#cmdoption-enable-oidc" >}}) command-line argument.

{{< /call-out >}}

The OIDCNative policy configures NGINX Plus as a relying party for OpenID Connect authentication using the built-in `ngx_http_oidc_module`. Unlike the NJS-based [`oidc`](#oidc) policy, the native implementation handles the entire OIDC flow within the NGINX core, including token exchange, session management, and front-channel logout.

For example, the following policy authenticates users against a Keycloak identity provider:

```yaml
spec:
  oidcNative:
    issuer: https://idp.example.com/realms/master
    clientID: nginx-plus
    clientSecret: oidc-secret
    scope: openid profile email
    logoutURI: /logout
    postLogoutRedirectURI: /_logout
```

{{< call-out class="note" >}}

This feature uses the NGINX [ngx_http_oidc_module](https://nginx.org/en/docs/http/ngx_http_oidc_module.html).

{{< /call-out >}}

### Prerequisites

Configure a resolver so NGINX Plus can resolve the identity provider's hostname for discovery and token exchange. Add the following to your ConfigMap:

```yaml
data:
  resolver-addresses: "kube-dns.kube-system.svc.cluster.local"
```

When you use the [zone synchronization]({{< ref "/nic/configuration/global-configuration/configmap-resource.md#zone-sync" >}}) feature, NGINX Ingress Controller synchronizes OIDC session data across all replicas. Put the ConfigMap in its final state, with or without zone sync turned on, before you create the OIDCNative policy and its referencing VirtualServer or Ingress. NGINX declares the native module's session zone with sync only when zone sync is turned on, and NGINX can't change the sync flag of an existing shared memory zone across a reload.

You can find a complete, runnable example [in the GitHub repository](https://github.com/nginx/kubernetes-ingress/blob/v{{< nic-version >}}/examples/custom-resources/oidc-native). It sets up a Keycloak identity provider, TLS secrets, a resolver ConfigMap, a client secret, the `oidcNative` policy, and a VirtualServer.

### Differences from the NJS-based OIDC policy

{{% table %}}

| Aspect | OIDC (NJS) | OIDCNative (native module) |
| --- | --- | --- |
| Implementation| NGINX JavaScript reference implementation | Built-in `ngx_http_oidc_module` |
| Discovery | Manual endpoint configuration (`authEndpoint`, `tokenEndpoint`, `jwksURI`) | Automatic through OpenID Connect Discovery (`issuer` or `configURL`) |
| Ingress Support | No | Yes, through `nginx.com/policies` annotation |
| Front-channel logout | Through NJS handler | Through `frontChannelLogoutURI` directive |
| PKCE | `pkceEnable` boolean | `pkce` enum (on/off), auto-detected from provider metadata by default |
| Multiple providers per host | One per VirtualServer | Multiple (unique provider per policy and resource combination) |

{{% /table %}}

{{< call-out class="important" >}}

`oidc` and `oidcNative` are mutually exclusive. A Policy resource must define only one of them. If you set both, NGINX Ingress Controller marks the Policy as Invalid.

On a VirtualServer, if you apply both an `oidc` policy and an `oidcNative` policy to the same route, that route gets a Warning status and returns a static 500 response.

{{< /call-out >}}

{{% table %}}

| Field | Description | Type | Required | Default |
| --- | --- | --- | --- | --- |
| `issuer` | The Issuer Identifier URL of the OpenID Provider. Must use the `https` scheme and exactly match the value of `issuer` in the OpenID Provider metadata. | `string` | Yes | -- |
| `clientID` | The client ID provided by your OpenID Connect provider. | `string` | Yes | -- |
| `clientSecret` | The name of the Kubernetes secret that stores the client secret. It must be in the same namespace as the Policy resource. Use a standard `Opaque` secret. Store the client secret under the key `client-secret`. Not required when PKCE is turned on with a public client. | `string` | No | -- |
| `configURL` | The URL of the OpenID Provider Configuration Information (discovery endpoint). Must include a path and use the `http` or `https` scheme. If not set, defaults to `<issuer>/.well-known/openid-configuration`. | `string` | No | `<issuer>/.well-known/openid-configuration` |
| `scope` | Space-separated list of OpenID Connect scopes. Must contain `openid`. Example: `"openid profile email"`. | `string` | No | `openid` |
| `redirectURI` | Overrides the default redirect URI path used for the authorization callback. | `string` | No | `/oidc_callback_<PROVIDER_NAME>` |
| `cookieName` | Sets the name of the session cookie. Must contain only letters, digits, and underscores. | `string` | No | `NGX_OIDC_<PROVIDER_NAME>` |
| `extraAuthArgs` | Additional query arguments appended to the authorization request URL. Example: `"display=page&prompt=login"`. | `string` | No | -- |
| `pkce` | Explicitly turns PKCE on or off. By default, NGINX Ingress Controller turns on PKCE automatically based on OpenID Provider metadata. | `string (on/off)` | No | -- |
| `logoutURI` | URI path for initiating session logout. Session logout is unavailable until this field is set. Use a path the attached route can serve, for example `/logout` for a policy on the `/` route, or `/tea/logout` for a policy on the `/tea` route. A path outside the attached route isn't matched by that route's location, so logout doesn't trigger. | `string` | No | -- |
| `postLogoutRedirectURI` | Path the user is returned to after logout completes. Must be a path on the same host, absolute URLs aren't supported. NGINX Ingress Controller generates an unauthenticated location at this path serving a plain-text confirmation, shared if multiple providers use the same path. | `string` | No | -- |
| `frontChannelLogoutURI` | URI path for OIDC front-channel logout. When set, the identity provider calls this URI in a hidden iframe during global logout, letting NGINX end the local session. | `string` | No | -- |
| `logoutTokenHint` | Adds the `id_token_hint` argument to the provider's logout endpoint when redirecting the user during logout. Required by some providers. | `bool` | No | `false` |
| `sessionTimeout` | Duration after which the session expires unless refreshed. Example: `"8h"`, `"30m"`. | `string` | No | `8h` |
| `userInfoEnable` | Turns on downloading of the UserInfo data and makes UserInfo claims available through `$oidc_claim_<name>` variables. | `bool` | No | `false` |
| `trustedCertSecret` | The name of the Kubernetes secret that stores the CA certificate for verifying the provider's TLS certificate. Use a standard `Opaque` secret. Store the certificate under the key `ca.crt`. | `string` | No | -- |
| `sslVerify` | Turns on verification of the OpenID Provider's TLS certificate. Set to false to skip verification (dev/test only). | `bool` | No | `true` |
| `sslName` | Overrides the TLS SNI name and Host header used when connecting to the OpenID Provider. Must be a valid DNS name and can't include a port. When unset, the hostname of the endpoint being called is used, taken from the provider's discovery metadata. | `string` | No | -- |
| `sslVerifyDepth` | Verification depth in the OpenID Provider TLS certificate chain. | `int` | No | `1` |
| `proxyBufferSize` | Buffer size used when proxying requests to the OpenID Provider. Applies to proxy_buffer_size and each buffer in proxy_buffers. | `string` | No | `32k` |

{{% /table %}}

### OIDCNative on Ingress

When using OIDCNative with Ingress resources, reference the policy through the `nginx.com/policies` annotation:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: webapp
  annotations:
    nginx.com/policies: "oidc-native-policy"
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - webapp.example.com
      secretName: tls-secret
  rules:
    - host: webapp.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: webapp-svc
                port:
                  number: 80
```

For mergeable Ingress, you can apply the policy at the master level (server-wide) or on individual minions (location-level):

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: webapp-master
  annotations:
    nginx.org/mergeable-ingress-type: "master"
    nginx.com/policies: "oidc-native-policy"
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - webapp.example.com
      secretName: tls-secret
  rules:
    - host: webapp.example.com
```

{{< call-out class="important" >}}

On Ingress, reference OIDCNative policies through `nginx.com/policies`, not `nginx.org/policies`.

Ingress resources don't support the NJS-based `oidc` policy.

{{< /call-out >}}

### OIDCNative merging behavior

A VirtualServer, VirtualServerRoute, or Ingress can reference only a single OIDCNative policy per context, and NGINX Ingress Controller ignores every subsequent reference. For example, this configuration references two policies:

```yaml
policies:
- name: oidc-policy-one
- name: oidc-policy-two
```

In this example, NGINX Ingress Controller uses the configuration from the first policy reference, `oidc-policy-one`, and ignores `oidc-policy-two`.

Multiple OIDCNative policies can coexist on the same host when applied to different routes (VirtualServer) or different mergeable Ingress minions. Each generates a unique `oidc_provider` block with its own session store.

If you override those paths and two policies on the same host claim the same one, for example by setting `redirectURI` to the same value, NGINX Ingress Controller rejects the conflicting policy and that route or minion returns a 500 response. `postLogoutRedirectURI` is the exception: providers may share it, and only one location is generated.

## Cache

The cache policy configures proxy caching, which improves performance by storing and serving cached responses to clients instead of proxying every request to upstream servers.

{{< call-out class="note" >}}

Subrequests may not function as expected and may cause issues when `cacheBackgroundUpdate` in a `Cache` policy and a `WAF` policy are applied together on the same route.

{{< /call-out >}}

For example, the following policy creates a cache zone named "mycache" with 10 MB of memory allocated, and caches all GET response codes for 30 seconds:

```yaml
cache:
  cacheZoneName: "mycache"
  cacheZoneSize: "10m"
  allowedCodes: ["any"]
  allowedMethods: ["GET"]
  time: "30s"
```

Here's an example with more specific configuration:

```yaml
cache:
  cacheZoneName: "mycache"
  cacheZoneSize: "100m"
  allowedCodes: [200, 301, 302]
  allowedMethods: ["GET", "POST"]
  time: "5m"
  levels: "1:2"
  overrideUpstreamCache: true
  inactive: "60m"
  useTempPath: false
  maxSize: "10g"
  minFree: "1g"
  manager:
    files: 100
    sleep: "50ms"
    threshold: "200ms"
  cacheKey: "$scheme$host$request_uri"
  cacheUseStale: [ "error", "timeout", "updating", "http_500" ]
  cacheRevalidate: true
  cacheBackgroundUpdate: true
  cacheMinUses: 1
  lock:
    enable: true
    timeout: "5s"
    age: "30s"
  conditions:
    noCache: [ "$cookie_nocache", "$arg_nocache" ]
    bypass: [ "$http_authorization" ]
```

{{< call-out class="note" >}}

This feature uses the NGINX [ngx_http_proxy_module](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_cache_path) `proxy_cache_path` and related directives.

{{< /call-out >}}

{{% table %}}

|Field | Description | Type | Required |
| --- | ---| ---| --- |
|``cacheZoneName`` | CacheZoneName defines the name of the cache zone. Must start with a lowercase letter, followed by alphanumeric characters or underscores, and end with an alphanumeric character. Single lowercase letters are also allowed. Examples: "cache", "my_cache", "cache1". | ``string`` | Yes |
|``cacheZoneSize`` | CacheZoneSize defines the size of the cache zone. Must be a number followed by a size unit: 'k' for kilobytes, 'm' for megabytes, or 'g' for gigabytes. Examples: "10m", "1g", "512k". | ``string`` | Yes |
|``allowedCodes`` | AllowedCodes defines which HTTP response codes should be cached. Accepts either: - The string "any" to cache all response codes (must be the only element) - A list of HTTP status codes as integers (100-599) Examples: ["any"], [200, 301, 404], [200]. Invalid: ["any", 200] (cannot mix "any" with specific codes). | ``[]IntOrString`` | No |
|``time`` | The default cache time for responses. Required when allowedCodes is specified. Must be a number followed by a time unit: 's' for seconds, 'm' for minutes, 'h' for hours, 'd' for days. Examples: "30s", "5m", "1h", "2d". | ``string`` | No |
|``allowedMethods`` | AllowedMethods defines which HTTP methods should be cached. Only "GET", "HEAD", and "POST" are supported by the NGINX `proxy_cache_methods` directive. GET and HEAD are always cached by default even if not specified. Maximum of 3 items allowed. Examples: ["GET"], ["GET", "HEAD", "POST"]. Invalid methods: PUT, DELETE, PATCH, and so on.  | ``[]string`` | No |
|``levels`` | Levels defines the cache directory hierarchy levels for storing cached files. Must be in format "X:Y" or "X:Y:Z" where X, Y, Z are either 1 or 2. This controls the number of subdirectory levels and their name lengths. Examples: "1:2", "2:2", "1:2:2". Invalid: "3:1", "1:3", "1:2:3". | ``string`` | No |
|``overrideUpstreamCache`` | OverrideUpstreamCache controls whether to override upstream cache headers (using the `proxy_ignore_headers` directive). When true, NGINX ignores cache-related headers from upstream servers like Cache-Control, Expires, and so on. Default: false. | ``bool`` | No |
|``cachePurgeAllow`` | CachePurgeAllow defines IP addresses or CIDR blocks allowed to purge cache. This feature is only available in NGINX Plus. Examples: ["192.168.1.100", "10.0.0.0/8", "::1"]. | ``[]string`` | No |
|``cacheKey`` | CacheKey defines a key for caching (`proxy_cache_key`). By default, "$scheme$proxy_host$uri". Must not contain command execution patterns: $(, `, ;, &&, || | ``string`` | No |
|``cacheUseStale`` | CacheUseStale determines in which cases a stale cached response can be used (`proxy_cache_use_stale`). Valid parameters: error, timeout, invalid_header, updating, http_500, http_502, http_503, http_504, http_403, http_404, http_429, off. | ``[]string`` | No |
|``cacheRevalidate`` | CacheRevalidate turns on revalidation of expired cache items using conditional requests (`proxy_cache_revalidate`). Uses "If-Modified-Since" and "If-None-Match" header fields. | ``bool`` | No |
|``cacheBackgroundUpdate`` | CacheBackgroundUpdate lets NGINX start a background subrequest to update an expired cache item (`proxy_cache_background_update`). NGINX returns a stale cached response to the client while it updates the cache. | ``bool`` | No |
|``cacheMinUses`` | CacheMinUses sets the number of requests after which NGINX Ingress Controller caches the response (`proxy_cache_min_uses`). | ``integer`` | No |
|``inactive`` | Inactive sets the time after which cached data that are not accessed get removed from the cache (inactive parameter). By default, inactive is set to 10 minutes. | ``string`` | No |
|``maxSize`` | MaxSize sets the maximum cache size (max_size parameter). When the size is exceeded, the cache manager removes the least recently used data. | ``string`` | No |
|``minFree`` | MinFree sets the minimum amount of free space required on the file system with cache (min_free parameter). When there is not enough free space, the cache manager removes the least recently used data. | ``string`` | No |
|``useTempPath`` | UseTempPath controls whether temporary files and the cache are put on different file systems (use_temp_path parameter). If set to false, NGINX puts temporary files directly in the cache directory (use_temp_path=off). Default: false (use_temp_path=off, which puts temp files directly in the cache directory for better performance). | ``bool`` | No |
|``manager`` | Manager configures the cache manager process parameters (manager_files, manager_sleep, manager_threshold). | ``object`` | No |
|``manager.files`` | Files sets the maximum number of files that the cache manager deletes in one iteration. During one iteration, the cache manager deletes no more than manager_files items (by default, 100). | ``integer`` | No |
|``manager.sleep`` | Sleep sets the pause between cache manager iterations. Between iterations, a pause configured by manager_sleep (by default, 50 milliseconds) is made. | ``string`` | No |
|``manager.threshold`` | Threshold sets the maximum duration of one cache manager iteration. The duration of one iteration is limited by manager_threshold (by default, 200 milliseconds). | ``string`` | No |
|``lock`` | Lock configures cache locking to prevent multiple identical requests from populating the same cache element simultaneously. | ``object`` | No |
|``lock.enable`` | Enable sets whether cache locking is turned on (`proxy_cache_lock`). When on, only one request at a time can populate a new cache element according to the `proxy_cache_key`. | ``bool`` | No |
|``lock.timeout`` | Timeout sets a timeout for `proxy_cache_lock`. When the time expires, NGINX passes the request to the proxied server, but it doesn't cache the response. | ``string`` | No |
|``lock.age`` | Age sets the maximum time a cache lock can be held (`proxy_cache_lock_age`). If the last request passed to the proxied server for populating a new cache element hasn't completed within the specified time, NGINX may pass one more request. | ``string`` | No |
|``conditions`` | Conditions defines when responses should not be cached or taken from cache. | ``object`` | No |
|``conditions.noCache`` | NoCache defines conditions under which the response won't be saved to a cache (`proxy_no_cache`). If at least one value of the string parameters isn't empty and isn't equal to "0", NGINX doesn't save the response. | ``[]string`` | No |
|``conditions.bypass`` | Bypass defines conditions under which the response won't be taken from a cache (`proxy_cache_bypass`). If at least one value of the string parameters isn't empty and isn't equal to "0", NGINX doesn't take the response from the cache. | ``[]string`` | No |

{{% /table %}}

### Cache merging behavior

A VirtualServer or VirtualServerRoute can reference multiple cache policies, but NGINX Ingress Controller applies only the first one. It ignores every subsequent reference.

## CORS

The CORS policy configures Cross-Origin Resource Sharing (CORS) headers.

{{< call-out class="note" >}}This feature uses the NGINX `add_header` directive.{{< /call-out >}}

Below is an example of a CORS policy configuring all the available options:

```yaml
apiVersion: k8s.nginx.org/v1
kind: Policy
metadata:
  name: cors-policy
spec:
  cors:
    allowOrigin:
      - "https://test.example.com"
      - "https://app.example.com"
      - "https://admin.example.com"

    allowMethods:
      - "GET"
      - "POST"
      - "PUT"

    allowHeaders:
      - "Content-Type"
      - "Authorization"
      - "X-Requested-With"
      - "X-API-Key"

    allowCredentials: true

    exposeHeaders:
      - "X-Total-Count"
      - "X-Page-Size"
      - "X-RateLimit-Remaining"
      - "X-RateLimit-Reset"

    maxAge: 3600 
    
```

{{% table %}}

|Field | Description | Type | Required |
| --- | ---| ---| --- |
|``allowOrigin`` | AllowOrigin defines the origins that are allowed to make cross-origin requests. Can be exact domains, single wildcards, or `*` for all origins. Examples: ["https://example.com", "https://*.mydomain.com", "*"] Security: When allowCredentials is true, wildcard "*" is not allowed. The server must specify explicit origins for credentialed requests. Ports: An origin can include a port, for example `https://app.example.com:8443`. A port must be a valid TCP port from 1 to 65535. If an origin's port falls outside this range, NGINX Ingress Controller rejects the Policy. |``array[string]`` | Yes |
|``allowMethods`` | AllowMethods defines the HTTP methods that are allowed for cross-origin requests. | ``array[string]`` | No |
|``allowHeaders`` | AllowHeaders defines the headers that are allowed in cross-origin requests. Common safe headers: ["Accept", "Accept-Language", "Content-Language", "Content-Type"] Custom headers: ["Authorization", "X-Requested-With", "X-Custom-Header"] |  ``array[string]`` | No |
|``allowCredentials`` | AllowCredentials indicates whether the response to the request can be exposed when the credentials flag is true. When used as part of a response to a preflight request, this indicates whether the actual request can be made using credentials. | ``boolean`` | No |
|``exposeHeaders`` |  ExposeHeaders defines the headers that browsers are allowed to access. Use this field to expose additional custom headers to the browser. Example: ["X-Total-Count", "X-Page-Size", "X-RateLimit-Remaining"] Note: Set-Cookie headers cannot be exposed through CORS per official MDN specification. | ``array[string]`` | No |
|``maxAge`` |  MaxAge defines how long (in seconds) the results of a preflight request can be cached. Default: 86400 (24 hours). | ``integer`` | No |

{{% /table %}}

{{< call-out class="note" >}}

If CORS is currently configured in deployments using `snippets` or `responseHeaders.add`, migrate those settings to the CORS policy and remove the duplicate configuration.

{{< /call-out >}}

### CORS merging behavior

A VirtualServer or VirtualServerRoute can reference multiple CORS policies, but NGINX Ingress Controller applies only the first one. It ignores every subsequent reference.

## WAF

{{< call-out class="note" >}} This feature uses the NGINX Plus [F5 WAF for NGINX module]({{< ref "/waf/" >}}). {{< /call-out >}}

{{< call-out class="note" >}}

Some policies use NGINX subrequests: `APIKey`, `ExternalAuth`, `JWT` with `jwksURI`, `OIDC`, and `OIDCNative`. NGINX Ingress Controller turns off F5 WAF for NGINX in the internal locations that serve these subrequests. As a result, you can apply these policies and a `WAF` policy to the same route. F5 WAF for NGINX continues to inspect client requests to the route.

A `Cache` policy with `cacheBackgroundUpdate` also uses subrequests. These subrequests may not work as expected when a `WAF` policy applies to the same route.

{{< /call-out >}}

The WAF policy configures NGINX Plus to secure client requests using F5 WAF for NGINX policies.

The fields you use depend on how you integrate F5 WAF for NGINX and how you manage policies. Each field lists the combinations it applies to. For the options and supported combinations, see [Choose an F5 WAF for NGINX deployment]({{< ref "/nic/integrations/waf/choose-deployment.md" >}}).

For example, the following policy turns on the referenced APPolicy. You can configure multiple APLogConfs with log destinations. This example uses CRD-based policy management: Policy Lifecycle Management (PLM) on the current F5 WAF for NGINX integration, or in-pod compilation on the legacy F5 WAF for NGINX integration.

```yaml
waf:
  enable: true
  apPolicy: "default/dataguard-alarm"
  securityLogs:
  - enable: true
    apLogConf: "default/logconf"
    logDest: "syslog:server=syslog-svc.default:514"
  - enable: true
    apLogConf: "default/logconf"
    logDest: "syslog:server=syslog-svc-secondary.default:514"
```

{{< call-out class="note" >}} The field `waf.securityLog` is deprecated and will be removed in a future release. NGINX Ingress Controller ignores it if `waf.securityLogs` is populated. {{< /call-out >}}

{{% table %}}

|Field | Description | Type | Required |
| ---| ---| ---| --- |
|``enable`` | Turns on F5 WAF for NGINX. | ``bool`` | Yes |
|``apPolicy`` | References an `APPolicy` resource by `[<NAMESPACE>/]<NAME>`. The meaning depends on the policy-management method. When you start the Ingress Controller with `-plm-storage-url`, it names an `appprotect.f5.com/v1` `APPolicy` that [Policy Lifecycle Management (PLM)]({{< ref "/nic/integrations/waf/current/plm-installation.md" >}}) must have compiled (`status.bundle.state == ready`). Otherwise, it names an `appprotect.f5.com/v1beta1` [APPolicy]({{< ref "/nic/integrations/waf/legacy/configuration.md#waf-policies" >}}) that NGINX Ingress Controller compiles in the pod. Mutually exclusive with `apBundle`. **Applies to:** Current integration with PLM, and legacy F5 WAF for NGINX integration with in-pod compilation. | `string` | No |
|``apBundle`` | The file name of a [local policy bundle]({{< ref "/nic/integrations/waf/current/local-bundles.md" >}}). NGINX Ingress Controller looks for the file in the bundle folder for the integration that it uses: `/etc/app_protect/bundles/` for the current F5 WAF for NGINX integration, or `/etc/nginx/waf/bundles/` for [the legacy F5 WAF for NGINX integration]({{< ref "/nic/integrations/waf/legacy/configuration.md#waf-bundles" >}}). To find your integration, see [Check which integration you run]({{< ref "/nic/integrations/waf/choose-deployment.md#check-which-integration-you-run" >}}). Mutually exclusive with ``apPolicy`` and ``apBundleSource``. **Applies to:** Current and legacy integrations, with local bundles. | ``string`` | No |
|``apBundleSource`` | [Remote source]({{< ref "/nic/integrations/waf/current/bundle-sources.md" >}}) for fetching the WAF policy bundle. Mutually exclusive with ``apBundle`` and ``apPolicy``. **Applies to:** Current integration, with bundle sources. | [waf.apBundleSource](#wafapbundlesource) | No |
|``securityLog.enable`` | **Deprecated:** Turns on the security log. | ``bool`` | No |
|``securityLog.apLogConf`` | **Deprecated:** The [F5 WAF for NGINX log conf]({{< ref "/nic/integrations/waf/legacy/configuration.md#waf-logs" >}}) resource. Accepts an optional namespace. Only works with ``apPolicy``. | ``string`` | No |
|``securityLog.apLogBundle`` | **Deprecated:** The [F5 WAF for NGINX log bundle]({{< ref "/nic/integrations/waf/current/local-bundles.md" >}}) resource. Uses the same bundle folder as `apBundle`. Only works with ``apBundle``. | ``string`` | No |
|``securityLog.logDest`` | **Deprecated:** The log destination for the security log. Only accepted variables are ``syslog:server=<IP_ADDRESS>; localhost; <FQDN>:<PORT>``, ``stderr``, ``<ABSOLUTE_PATH_TO_FILE>``. | ``string`` | No |
|``securityLogs`` | Config for security log destinations. | [waf.securityLogs](#wafsecuritylogs) | No |

{{% /table %}}

### WAF.SecurityLogs

{{% table %}}

|Field | Description | Type | Required |
| ---| ---| ---| --- |
|``enable`` | Turns on the security log. | ``bool`` | No |
|``apLogConf`` | References an `APLogConf` resource by `[<NAMESPACE>/]<NAME>`. Like `apPolicy`, the meaning depends on the policy-management method. When you start the Ingress Controller with `-plm-storage-url`, it names an `appprotect.f5.com/v1` `APLogConf` that PLM must have compiled (`status.bundle.state == ready`). Otherwise, it names an `appprotect.f5.com/v1beta1` [APLogConf]({{< ref "/nic/integrations/waf/legacy/configuration.md#waf-logs" >}}) that NGINX Ingress Controller compiles in the pod. Only works with `apPolicy`. **Applies to:** Current integration with PLM, and legacy F5 WAF for NGINX integration with in-pod compilation. | ``string`` | No |
|``apLogBundle`` | The file name of a [log bundle]({{< ref "/nic/integrations/waf/current/local-bundles.md" >}}). NGINX Ingress Controller looks for the file in the same bundle folder as `apBundle`. Only works with ``apBundle``. Mutually exclusive with ``apLogBundleSource``. **Applies to:** Current and legacy integrations, with local bundles. | ``string`` | No |
|``apLogBundleSource`` | [Remote source]({{< ref "/nic/integrations/waf/current/bundle-sources.md" >}}) for fetching the log profile bundle. Mutually exclusive with ``apLogBundle``. **Applies to:** Current integration, with bundle sources. | [waf.apBundleSource](#wafapbundlesource) | No |
|``logDest`` | The log destination for the security log. Only accepted variables are ``syslog:server=<IP_ADDRESS>; localhost; <FQDN>:<PORT>``, ``stderr``, ``<ABSOLUTE_PATH_TO_FILE>``. | ``string`` | No |

{{% /table %}}

### WAF.ApBundleSource

The `apBundleSource` object configures how NGINX Ingress Controller fetches a pre-compiled WAF bundle from a remote source. `waf.securityLogs[].apLogBundleSource` uses the same fields. NGINX Ingress Controller supports three source types:

- **N1C (NGINX One Console)** -- fetch policies compiled and managed through NGINX One Console. See [policy docs]({{< ref "/nginx-one-console/waf-integration/policy/_index.md" >}}).
- **NIM (NGINX Instance Manager)** -- fetch policies compiled and managed through NGINX Instance Manager. See [bundle docs]({{< ref "/nim/waf-integration/policies-and-logs/bundles/create-bundle.md" >}}).
- **HTTPS** -- fetch compiled `.tgz` bundles from any HTTPS server or endpoint.

For details and examples, see [Fetch policy bundles from a remote source]({{< ref "/nic/integrations/waf/current/bundle-sources.md" >}}). Bundle sources apply to the current F5 WAF for NGINX integration.

{{% table %}}

|Field | Description | Type | Required |
| ---| ---| ---| --- |
|``type`` | Source backend: ``N1C`` (NGINX One Console), ``NIM`` (NGINX Instance Manager), or ``HTTPS``. Defaults to ``HTTPS``. | ``string`` | No |
|``url`` | Tenant URL for ``N1C``/``NIM``, or full ``.tgz`` bundle URL for ``HTTPS``. Must use ``https://``. | ``string`` | Yes |
|``name`` | Management-plane policy name for ``N1C``/``NIM``. For ``apLogBundleSource``, set this to the log profile name. Ignored for ``HTTPS``. | ``string`` | No |
|``namespace`` | Management-plane namespace or tenant. Required for ``N1C``. Not used for ``NIM`` or ``HTTPS``. | ``string`` | No |
|``enablePolling`` | Optional. Defaults to ``false``. When ``false`` or unset, NGINX Ingress Controller fetches the bundle once at policy creation or update. When ``true``, NGINX Ingress Controller re-fetches the bundle at ``pollInterval``. | ``bool`` | No |
|``pollInterval`` | How often to re-fetch when ``enablePolling`` is ``true``. Minimum ``1m``, default ``5m``. | ``string`` | No |
|``secret`` | Secret in the same namespace as the Policy. For `N1C` and `NIM`, use a standard `Opaque` secret with the credentials under `token`, or under `username` and `password`. For `HTTPS`, use a `kubernetes.io/tls` secret for client mTLS, with `tls.crt` and `tls.key`. | ``string`` | No |
|``trustedCertSecret`` | The name of the Kubernetes secret that stores a custom CA certificate for verifying the server TLS certificate. It must be in the same namespace as the Policy. Use a standard `Opaque` secret. Store the certificate under the key `ca.crt`. | ``string`` | No |
|``insecureSkipVerify`` | Turns off TLS certificate verification. Not recommended for production. | ``bool`` | No |
|``verifyChecksum`` | Turns on SHA-256 verification of the downloaded bundle. HTTPS only. | ``bool`` | No |
|``timeout`` | Time limit for a single bundle fetch request. Default ``60s``. | ``string`` | No |
|``retryAttempts`` | Number of additional fetch attempts after a temporary fetch error (for example, a timeout or HTTP 5xx). Valid range is ``1``-``10``. | ``int`` | No |

{{% /table %}}

For example, see the snippets below:

for NGINX Instance Manager:

```yaml
spec:
  waf:
    enable: true
    apBundleSource:
      type: NIM
      url: "https://<NIM_FQDN>"
      name: "<POLICY_NAME>"
      secret: "nim-credentials"
      enablePolling: true
      pollInterval: "5m"
    securityLogs:
    - enable: true
      apLogBundleSource:
        type: NIM
        url: "https://<NIM_FQDN>"
        name: "<LOG_PROFILE_NAME>"
        secret: "nim-credentials"
        enablePolling: true
        pollInterval: "5m"
      logDest: "stderr"
```

Replace the placeholders as follows:

- `<NIM_FQDN>`: the fully qualified domain name (FQDN) of your NGINX Instance Manager host
- `<POLICY_NAME>`: the name of your policy
- `<LOG_PROFILE_NAME>`: the name of your log profile

for NGINX One Console:

```yaml
spec:
  waf:
    enable: true
    apBundleSource:
      type: N1C
      url: "https://<TENANT>.console.ves.volterra.io"
      name: "<POLICY_NAME>"
      namespace: "default"
      secret: "n1c-credentials"
      enablePolling: true
      pollInterval: "5m"
    securityLogs:
    - enable: true
      apLogBundleSource:
        type: N1C
        url: "https://<TENANT>.console.ves.volterra.io"
        name: "secops_dashboard"
        namespace: "default"
        secret: "n1c-credentials"
        enablePolling: true
        pollInterval: "5m"
      logDest: "stderr"
```

Replace `<TENANT>` with your NGINX One Console tenant hostname.

For HTTPS:

```yaml
spec:
  waf:
    enable: true
    apBundleSource:
      url: "https://bundle-server.default.svc.cluster.local/bundles/attack-signatures-blocking.tgz"
      secret: "bundle-client-tls"
      trustedCertSecret: "bundle-server-ca"
      enablePolling: true
      pollInterval: "5m"
    securityLogs:
    - enable: true
      apLogBundleSource:
        url: "https://bundle-server.default.svc.cluster.local/bundles/log-default.tgz"
        secret: "bundle-client-tls"
        trustedCertSecret: "bundle-server-ca"
        enablePolling: true
        pollInterval: "5m"
      logDest: "stderr"
```

### WAF merging behavior

A VirtualServer or VirtualServerRoute can reference multiple WAF policies, but NGINX Ingress Controller applies only the first one. It ignores every subsequent reference. For example, this configuration references two policies:

```yaml
policies:
- name: waf-policy-one
- name: waf-policy-two
```

In this example, NGINX Ingress Controller uses the configuration from the first policy reference, `waf-policy-one`, and ignores `waf-policy-two`.

## HSTS

The HSTS policy sets up [HTTP Strict Transport Security](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Strict-Transport-Security). It instructs browsers to enforce HTTPS connections to the host for a specified duration.

For example, the following policy sets an HSTS duration of 30 days and extends the policy to all host subdomains:

```yaml
hsts:
  maxAge: 2592000
  includeSubDomains: true
```

When you deploy NGINX Ingress Controller behind a proxy or load balancer that terminates TLS upstream, set `behindProxy` to `true`. In this mode, NGINX uses the `X-Forwarded-Proto` request header to determine whether the connection is HTTPS, instead of checking the `$https` variable directly:

```yaml
hsts:
  maxAge: 2592000
  behindProxy: true
```

A VirtualServer that references an HSTS policy must:

- Use [TLS termination]({{< ref "/nic/configuration/virtualserver-and-virtualserverroute-resources.md#virtualservertls" >}}), or set `behindProxy` to `true` if TLS is terminated upstream.
- Reference the policy in the VirtualServer [spec]({{< ref "/nic/configuration/virtualserver-and-virtualserverroute-resources.md#virtualserver-specification" >}}). You can't reference an HSTS policy in a [route]({{< ref "/nic/configuration/virtualserver-and-virtualserverroute-resources.md#virtualserverroute" >}}) or in a VirtualServerRoute [subroute]({{< ref "/nic/configuration/virtualserver-and-virtualserverroute-resources.md#virtualserverroutesubroute" >}}).

If a resource doesn't meet these conditions, NGINX sends status code `500` to clients.

{{< call-out class="note" >}}

This feature uses the NGINX `add_header` directive and the [ngx_http_ssl_module](https://nginx.org/en/docs/http/ngx_http_ssl_module.html) `$https` variable.

{{< /call-out >}}

{{% table %}}

|Field | Description | Type | Required | Default |
| ---| ---| ---| --- | --- |
|`maxAge` | Sets the duration in seconds that the browser should cache and enforce the HSTS policy. | `int` | Yes | -- |
|`includeSubDomains` | Extends the HSTS policy to all subdomains of the host. | `bool` | No | `false` |
|`behindProxy` | Sets the HSTS header based on the `X-Forwarded-Proto` request header rather than the `$https` variable. Set this to `true` when you deploy NGINX Ingress Controller behind a proxy or load balancer that terminates TLS upstream. | `bool` | No | `false` |
|`preload` | Adds the domain to browsers' [HSTS preload lists](https://hstspreload.org/). Requires `includeSubDomains` to be set to `true` and `maxAge` to be at least 31536000 (one year). | `bool` | No | `false` |

{{% /table %}}

{{< call-out class="important" >}}

HSTS instructs browsers to enforce HTTPS for the duration of `maxAge`. Deleting the policy doesn't clear the browser's cached directive, so users may be unable to access the application over HTTP until the cached policy expires.

To remove HSTS safely, first set `maxAge` to `0` and apply the updated policy. This instructs browsers to expire the cached directive immediately. Once applied, remove the policy reference from the VirtualServer and delete the policy resource.

See the MDN documentation on [HSTS expiration](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Strict-Transport-Security#expiration) for more details.

{{< /call-out >}}

### HSTS merging behavior

A VirtualServer can reference only a single HSTS policy, and NGINX Ingress Controller ignores every subsequent reference. For example, this configuration references two policies:

```yaml
policies:
- name: hsts-policy-one
- name: hsts-policy-two
```

In this example, NGINX Ingress Controller uses the configuration from the first policy reference, `hsts-policy-one`, and ignores `hsts-policy-two`.

## What's next

Learn how to [manage Policy resources with kubectl]({{< ref "/nic/configuration/policy-resource/using-policy.md" >}}).
