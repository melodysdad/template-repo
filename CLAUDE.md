# Lambda Service Development Guidelines



## Infrastructure

- Use AWS CDK (TypeScript) for all infrastructure definitions

- Follow the pattern established in [link to example service repo once you have one]



## Testing

- Use Vitest for all testing (unit, integration, e2e)

- Pre-push hooks must run linting and tests

- Aim for [X]% coverage on business logic (pick your number)



## Logging

- Use Pino for all logging, NOT console.log

- Log at appropriate levels (info, warn, error, debug)

- Include request IDs in all logs for tracing



## Documentation

- Create OpenAPI spec at `openapi.yaml` in repo root

- Create README.md in repo root with:

    - Service purpose and scope

    - Key endpoints summary

    - Local development setup

    - Environment variables required
### Service Library
IMPORTANT
- The service name is always the GitHub repository name. 
Use ${{ github.event.repository.name }} in GitHub Actions.
- GitHub Actions MUST commit and push README.md and openapi.yaml to git@github.com:melodysdad/service-documents.git subdirectories named after the the services git repo after successful dev deployment



## Cross-Service Integration

- Before integrating with another service, review its documentation at git@github.com:melodysdad/service-documents.git in the directory with the service name. 

- All service contracts are defined via OpenAPI specs at the above location



## Architecture Principles

- Microservices should have clear boundaries

- Keep services focused on single domains

- "Cattle not pets" - prefer rewriting over complex maintenance

