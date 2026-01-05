\# Lambda Service Development Guidelines



\## Infrastructure

\- Use AWS CDK (TypeScript) for all infrastructure definitions

\- Follow the pattern established in \[link to example service repo once you have one]



\## Testing

\- Use Vitest for all testing (unit, integration, e2e)

\- Pre-push hooks must run linting and tests

\- Aim for \[X]% coverage on business logic (pick your number)



\## Logging

\- Use Pino for all logging, NOT console.log

\- Log at appropriate levels (info, warn, error, debug)

\- Include request IDs in all logs for tracing



\## Documentation

\- Create OpenAPI spec at `openapi.yaml` in repo root

\- Create README.md in repo root with:

&nbsp; - Service purpose and scope

&nbsp; - Key endpoints summary

&nbsp; - Local development setup

&nbsp; - Environment variables required

\- GitHub Actions must publish both to s3://\[bucket-name]/services/\[service-name]/ after successful dev deployment



\## Cross-Service Integration

\- Before integrating with another service, review its documentation at https://docs.glennsbuilds.com/services/

\- All service contracts are defined via OpenAPI specs at the above location



\## Architecture Principles

\- Microservices should have clear boundaries

\- Keep services focused on single domains

\- "Cattle not pets" - prefer rewriting over complex maintenance

