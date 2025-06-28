# [Swagger](https://swagger.io/)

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

##### Anchors, Aliases

```yaml
# Anchors
&name

# Aliases
*name
<<: *name
```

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