# [Swagger](https://swagger.io/)

- [Swagger Documentation](https://swagger.io/docs/)

## Tools

- [Swagger Editor](https://swagger.io/tools/swagger-editor/)
  - Editor
  - [GitHub](https://github.com/swagger-api/swagger-editor)
- [Swagger UI](https://swagger.io/tools/swagger-ui/)
  - Documentation Visualizer
  - [GitHub](https://github.com/swagger-api/swagger-ui)
- [Swagger Codegen](https://swagger.io/tools/swagger-codegen/)
  - Code Generator
  - [GitHub](https://github.com/swagger-api/swagger-codegen)

## OpenAPI Specification (OAS)

- RESTful APIs (REST APIs)
  - REST(REpresentational State Transfer)

### Versions

`OAS` is versioned using [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html).

- [OAS Latest](https://swagger.io/specification/)
- [OAS 2.0](https://swagger.io/specification/v2/)

### Formats

- [YAML](https://yaml.org/)
  - [Version 1.2](https://yaml.org/spec/1.2/spec.html)
- [JSON](https://www.json.org/)

### Schemas

- [OAS Latest](https://swagger.io/specification/#schema)
- [OAS 2.0](https://swagger.io/specification/v2/#schema)

#### [JSON Schema](https://json-schema.org/)

### OpenAPI document

<details>
<summary>Minimal <u>openapi.yaml</u></summary>

```yaml
openapi: 3.0.3
info:
  title: Test
  version: 0.1.0
paths:
  /test:
    get:
      responses:
        default:
          description: Default response.
```

</details>

- [Parameter Object](https://swagger.io/specification/#parameter-object)
  - [Style Values](https://swagger.io/specification/#style-values)

Tips

- Only `parameters`, `requestBody` and `responses` support multiple [examples](https://swagger.io/docs/specification/v3_0/adding-examples/).

#### [YAML](https://yaml.org/)

##### Nodes

- Scalar
- Sequence
- Mapping

##### Node Styles

- Block Style
- Flow Style

```yaml
# Empty Sequences
[]
# Empty Mappings
{}
```

##### Tags

<details>
<summary>Untagged</summary>

```yaml
Scalar: 100
```

</details>

<details>
<summary>Explicit</summary>

```yaml
Scalar: !<tag:yaml.org,2002:int> 100

# Shorthands
Scalar: !!int 100
```

</details>

[Language-Independent Types](https://yaml.org/type/)

##### Anchors, Aliases

###### Anchors

<details>
<summary>Scalar</summary>

```yaml
# Scalar
Scalar: &name
  100
```

Anchor Scalar Node `100`

</details>

<details>
<summary>Sequence</summary>

```yaml
# Sequence
Sequence: &name
  - 100
  - 200
  - 300
```

Anchor Sequence Node `[100, 200, 300]`

</details>

<details>
<summary>Mapping</summary>

```yaml
# Mapping
Mapping: &name
  a: 100
  b: 200
  c: 300
```

Anchor Mapping Node `{ a: 100, b: 200, c: 300 }`

</details>

###### Aliases

```yaml
Alias: *name
```

<details>
<summary>Merge one map</summary>

```yaml
Alias:
  <<: *name
  d: 400
```

Alias is `{ a: 100, b: 200, c: 300, d: 400 }`

</details>

<details>
<summary>Merge multiple maps</summary>

```yaml
Mapping: &name2
  d: 400
  e: 500
  f: 600

Alias:
  <<: *name
  <<: *name2
```

Alias is `{ a: 100, b: 200, c: 300, d: 400, e: 500, f: 600 }`

</details>

<details>
<summary>Override</summary>

```yaml
Alias:
  <<: *name
  a: 800
```

Alias is `{ a: 800, b: 200, c: 300 }`

</details>

#### [Redocly](https://redocly.com/)

- bundle
- build-docs
- lint

#### Implementation (nodejs-server)

- _\<nodejs-server\>_
  - index.js
  - api
    - openapi.yaml
  - controllers
    - **Default**.js
      - It seems to be separated by tag name.
  - service
    - **Default**Service.js
      - Implement on this code.
  - node_modules
    - [oas3-tools](https://www.npmjs.com/package/oas3-tools)

### [OpenAPI Initiative](https://www.openapis.org/)

- [GitHub](https://github.com/OAI)

## AsyncAPI Specification

- Event-driven APIs

### [AsyncAPI Initiative](https://www.asyncapi.com/)

- [GitHub](https://github.com/asyncapi)

# [RAML](https://raml.org/)

`RESTful API Modeling Language`

[raml-spec](https://github.com/raml-org/raml-spec)

# [HTTP Status](https://developer.mozilla.org/docs/Web/HTTP/Reference/Status)

## [503 Service Unavailable](https://developer.mozilla.org/ja/docs/Web/HTTP/Reference/Status/503)

- server maintenance
