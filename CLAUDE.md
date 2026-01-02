# Serverless TypeScript Template

A production-ready template for building serverless APIs with TypeScript, AWS Lambda, and the Serverless Framework, featuring comprehensive CI/CD, testing, and code quality tools.

## Architecture

### Infrastructure

This template provides a fully serverless architecture deployed on AWS:

- **Runtime**: Node.js 20.x on AWS Lambda
- **Database**: DynamoDB with on-demand billing
- **API Gateway**: HTTP API (v2) with optional JWT authorizer
- **Deployment**: Serverless Framework v3
- **CI/CD**: GitHub Actions with yarn
- **Package Manager**: Yarn for faster, deterministic builds

### AWS Services

- **Lambda**: Serverless compute for API handlers
- **DynamoDB**: NoSQL database with GSI support for efficient querying
- **API Gateway**: HTTP endpoints with built-in authorization options
- **CloudWatch**: Centralized logging and monitoring
- **IAM**: Fine-grained permissions for Lambda functions

### Key Features

- ✅ TypeScript with strict mode
- ✅ ESLint + Prettier for code quality
- ✅ Jest for unit testing with coverage
- ✅ GitHub Actions CI/CD pipeline
- ✅ Environment-based deployments (dev/prod)
- ✅ AWS OIDC authentication (no long-lived credentials)
- ✅ Serverless Framework plugin for TypeScript compilation

## Development Workflow

### Prerequisites

- Node.js 20.x or later
- Yarn package manager (`npm install -g yarn`)
- AWS CLI configured with credentials
- Serverless Framework CLI (`yarn global add serverless`)

### Setup

```bash
# Install dependencies
yarn install

# Copy environment template (if exists)
cp .env.example .env

# Configure your environment variables
# Edit .env with your AWS resource IDs
```

### Development Commands

```bash
# Type checking and compilation
yarn build

# Linting
yarn lint          # Check for issues
yarn lint --fix    # Auto-fix issues

# Formatting
yarn format        # Format code
yarn format:check  # Check formatting

# Testing
yarn test               # Run tests
yarn test:watch         # Watch mode
yarn test:coverage      # With coverage report

# Local development (if using serverless-offline)
yarn sls offline

# Deploy
yarn deploy:dev    # Deploy to dev environment
yarn deploy:prod   # Deploy to production
```

## Best Practices

### Code Quality Standards

This template enforces strict code quality standards:

1. **TypeScript Strict Mode**: Comprehensive type checking with no implicit any
2. **ESLint**: TypeScript-aware linting with recommended rules
3. **Prettier**: Consistent code formatting across the team
4. **Jest**: Unit tests with configurable coverage thresholds
5. **Pre-commit Checks**: Automated via CI/CD pipeline

### Pre-Commit Checklist

Before committing code, ensure:

- [ ] `yarn lint` passes without errors
- [ ] `yarn build` compiles successfully
- [ ] `yarn test` passes all tests
- [ ] Code coverage meets minimum thresholds (configurable in `jest.config.js`)
- [ ] New features include tests
- [ ] Environment variables are documented

### Testing Strategy

**Unit Tests**: Test individual functions and modules in isolation
- Mock external dependencies (AWS SDK, databases, APIs)
- Test business logic and edge cases
- Use descriptive test names

**Integration Tests**: Test handler functions with mocked AWS services
- Verify request/response flow
- Test authentication/authorization
- Validate error handling

**Coverage Requirements** (configurable in `jest.config.js`):
- Statements: 75-80%
- Branches: 75-80%
- Functions: 75-80%
- Lines: 75-80%

### Code Style Guidelines

- Use TypeScript strict mode
- Prefer `const` over `let`, never use `var`
- Use async/await over raw promises
- Document public functions with JSDoc comments
- Follow single responsibility principle
- Keep functions small and focused
- Use descriptive variable and function names
- Avoid nested callbacks and promise chains

### Serverless.yml Best Practices

**Handler Paths**: Always point to source TypeScript files
```yaml
functions:
  myFunction:
    handler: src/handlers/my-function.handler  # Not build/handlers
```

**Environment Variables**: Define at provider level for shared variables
```yaml
provider:
  environment:
    TABLE_NAME: ${self:service}-table-${sls:stage}
    STAGE: ${sls:stage}
```

**IAM Permissions**: Use least privilege principle
```yaml
provider:
  iam:
    role:
      statements:
        - Effect: Allow
          Action:
            - dynamodb:GetItem
            - dynamodb:PutItem
          Resource: arn:aws:dynamodb:${aws:region}:${aws:accountId}:table/*
```

**DynamoDB Tables**: Use on-demand billing for unpredictable workloads
```yaml
resources:
  Resources:
    MyTable:
      Type: AWS::DynamoDB::Table
      Properties:
        BillingMode: PAY_PER_REQUEST  # Scales automatically
```

## CI/CD Pipeline

### GitHub Actions Workflow

The template includes a complete CI/CD pipeline:

**On Push to Main:**
1. Install dependencies with yarn
2. Run linter (`yarn lint`)
3. Check formatting (`yarn format:check`)
4. Build TypeScript (`yarn build`)
5. Run tests with coverage (`yarn test:coverage`)
6. Deploy to dev environment (automatic)

**Manual Deploy to Production:**
- Trigger via GitHub Actions UI
- Requires manual approval
- Uses production environment secrets

### Required GitHub Secrets

Configure these secrets in your GitHub repository settings:

**AWS Authentication (OIDC - Recommended):**
- `AWS_ROLE_ARN`: IAM role ARN for GitHub Actions OIDC

**Environment-Specific:**
- Any environment variables needed by your Lambda functions
- Separate secrets for dev and prod environments

### Setting Up AWS OIDC

AWS OIDC allows GitHub Actions to authenticate without long-lived credentials:

1. Create an OIDC identity provider in AWS IAM
2. Create an IAM role with trust policy for GitHub
3. Attach necessary permissions to the role
4. Add `AWS_ROLE_ARN` to GitHub secrets

See: [AWS OIDC for GitHub Actions](https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services)

## Deployment

### Serverless Framework Deployment

The Serverless Framework handles:
- TypeScript compilation (via `serverless-plugin-typescript`)
- Lambda function packaging
- CloudFormation stack creation/updates
- API Gateway configuration
- DynamoDB table provisioning

### Development Environment

```bash
# Deploy to dev
yarn deploy:dev

# Behind the scenes:
# 1. serverless-plugin-typescript compiles TypeScript
# 2. Functions are packaged individually for optimal size
# 3. CloudFormation stack is created/updated
# 4. API Gateway endpoints are configured
# 5. Environment variables are injected
```

### Production Environment

```bash
# Deploy to prod (use with caution)
yarn deploy:prod
```

**Recommended**: Use GitHub Actions for production deployments with manual approval gates.

### Rollback

```bash
# List previous deployments
serverless deploy list --stage dev

# Rollback to specific version
serverless rollback --timestamp <timestamp> --stage dev
```

### Deployment Troubleshooting

**Handler not found errors:**
- Ensure handler paths in `serverless.yml` point to `src/` not `build/`
- Let `serverless-plugin-typescript` handle compilation

**Permission errors:**
- Check IAM role has necessary permissions
- Verify AWS credentials are configured

**Timeout during deployment:**
- Large Lambda packages may take time
- Check CloudFormation console for detailed progress

## Security Best Practices

### Authentication & Authorization

**API Gateway Authorizers:**
```yaml
httpApi:
  authorizers:
    jwtAuthorizer:
      type: jwt
      identitySource: $request.header.Authorization
      issuerUrl: https://cognito-idp.${aws:region}.amazonaws.com/${env:USER_POOL_ID}
      audience:
        - ${env:USER_POOL_CLIENT_ID}
```

**Lambda Function Security:**
- Never hardcode credentials
- Use environment variables for configuration
- Rotate secrets regularly
- Apply principle of least privilege to IAM roles

### Environment Variables

**Never commit secrets to version control:**
- Use `.env` files for local development (add to `.gitignore`)
- Use AWS Systems Manager Parameter Store for deployed environments
- Use GitHub Secrets for CI/CD pipeline
- Inject secrets at deployment time via Serverless Framework

**Example .env structure:**
```bash
# AWS Resources
TABLE_NAME=my-service-table-dev
REGION=us-east-1

# External Services
API_KEY=your-api-key-here  # Never commit this file!
```

## Monitoring & Observability

### CloudWatch Logs

Lambda functions automatically log to CloudWatch:
- Log group: `/aws/lambda/{functionName}`
- Default retention: 30 days (configure in `serverless.yml`)
- Log levels: ERROR, WARN, INFO, DEBUG

**Structured Logging:**
```typescript
console.log(JSON.stringify({
  level: 'INFO',
  message: 'User created',
  userId: user.id,
  timestamp: new Date().toISOString()
}));
```

### CloudWatch Metrics

Monitor these key metrics:
- **Lambda Invocations**: Track function call frequency
- **Lambda Errors**: Monitor failure rates
- **Lambda Duration**: Identify performance issues
- **API Gateway 4xx/5xx**: Track client and server errors
- **DynamoDB Throttles**: Watch for capacity issues

### Alarms & Notifications

Set up CloudWatch alarms for:
- Lambda error rate > threshold
- API Gateway 5xx errors
- DynamoDB throttling events
- Lambda concurrent executions near limit

## Troubleshooting

### Common Issues

**Build failures:**
```bash
# Clear build cache
rm -rf build/ node_modules/
yarn install
yarn build
```

**Deployment failures:**
```bash
# Verify AWS credentials
aws sts get-caller-identity

# Check Serverless configuration
serverless print --stage dev

# View detailed deployment logs
serverless deploy --stage dev --verbose
```

**Test failures:**
```bash
# Run specific test file
yarn test path/to/test-file

# Run with verbose output
yarn test --verbose

# Debug mode
node --inspect-brk node_modules/.bin/jest --runInBand
```

**Lambda timeout errors:**
- Increase timeout in `serverless.yml` (default: 6s, max: 900s)
- Optimize database queries
- Use connection pooling for external services
- Consider async processing for long-running tasks

**Cold start issues:**
- Keep Lambda package size small
- Use provisioned concurrency for critical functions
- Implement connection reuse (`AWS_NODEJS_CONNECTION_REUSE_ENABLED=1`)
- Consider Lambda layers for shared dependencies

## Project Structure

```
.
├── src/
│   ├── handlers/          # Lambda function handlers
│   │   └── example.ts     # Example handler
│   ├── lib/               # Shared libraries
│   │   ├── database.ts    # Database operations
│   │   ├── errors.ts      # Custom error classes
│   │   └── utils.ts       # Utility functions
│   └── types/             # TypeScript type definitions
│       └── index.ts       # Shared types
├── tests/                 # Test files
│   └── unit/              # Unit tests
│       └── handlers/      # Handler tests
├── .github/
│   └── workflows/         # CI/CD workflows
│       └── deploy.yml     # Main deployment workflow
├── serverless.yml         # Serverless Framework configuration
├── tsconfig.json          # TypeScript configuration
├── tsconfig.eslint.json   # TypeScript config for ESLint
├── jest.config.js         # Jest configuration
├── .eslintrc.js           # ESLint configuration
├── .prettierrc            # Prettier configuration
├── package.json           # Dependencies and scripts
└── yarn.lock              # Yarn lock file (commit this!)
```

## Using This Template

### Getting Started

1. **Use this template** on GitHub to create a new repository
2. **Clone your new repository**
3. **Update project metadata:**
   - `package.json`: Update `name`, `description`, `author`
   - `serverless.yml`: Update `service` name
   - `CLAUDE.md`: Update with your service details

4. **Configure environment:**
   - Create `.env.example` with required variables
   - Set up AWS resources (DynamoDB tables, etc.)
   - Configure GitHub Secrets for CI/CD

5. **Customize handlers:**
   - Add your Lambda functions in `src/handlers/`
   - Update `serverless.yml` with your functions and events
   - Add corresponding tests in `tests/unit/handlers/`

6. **Deploy:**
   ```bash
   yarn deploy:dev
   ```

### Customization Tips

**Adding New Lambda Functions:**
1. Create handler in `src/handlers/`
2. Add function definition to `serverless.yml`
3. Create unit tests
4. Deploy and test

**Adding DynamoDB Tables:**
1. Define table in `serverless.yml` under `resources`
2. Add table name to environment variables
3. Grant IAM permissions to Lambda functions
4. Create helper functions in `src/lib/database.ts`

**Adding External APIs:**
1. Install SDK: `yarn add <package>`
2. Create wrapper in `src/lib/`
3. Mock in tests
4. Add API keys to environment variables

**Changing Coverage Thresholds:**
Edit `jest.config.js`:
```javascript
coverageThreshold: {
  global: {
    branches: 75,
    functions: 75,
    lines: 75,
    statements: 75,
  },
}
```

## Performance Optimization

### Lambda Optimization

- **Package Size**: Keep under 50MB uncompressed
- **Memory**: Start with 512MB, adjust based on CloudWatch metrics
- **Timeout**: Set to minimum required (default 6s)
- **Cold Starts**: Use provisioned concurrency for latency-sensitive functions

### DynamoDB Optimization

- **Indexes**: Use GSI/LSI for query patterns
- **Partition Keys**: Distribute data evenly
- **On-Demand Billing**: Start here, switch to provisioned if needed
- **TTL**: Enable for automatic data expiration

### API Gateway Optimization

- **Caching**: Enable for GET requests
- **Throttling**: Set per-route limits
- **Request Validation**: Validate at API Gateway level
- **Compression**: Enable payload compression

## Resources & References

### Official Documentation
- [Serverless Framework Docs](https://www.serverless.com/framework/docs)
- [AWS Lambda Best Practices](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html)
- [DynamoDB Best Practices](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/best-practices.html)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [Jest Documentation](https://jestjs.io/docs/getting-started)

### Serverless Framework Plugins
- [serverless-plugin-typescript](https://github.com/prisma-labs/serverless-plugin-typescript)
- [serverless-offline](https://github.com/dherault/serverless-offline) - Local development
- [serverless-plugin-warmup](https://github.com/juanjoDiaz/serverless-plugin-warmup) - Prevent cold starts

### Tools & Libraries
- [Middy](https://middy.js.org/) - Middleware for Lambda functions
- [AWS SDK v3](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/) - Modular AWS SDK
- [Zod](https://github.com/colinhacks/zod) - TypeScript schema validation

## Contributing

1. Create a feature branch from `main`
2. Make changes following code style guidelines
3. Run quality checks: `yarn lint && yarn test && yarn build`
4. Commit with descriptive messages
5. Push and create a Pull Request
6. Ensure CI passes before merging
7. Squash and merge to keep history clean

## License

MIT

---

**Built with ❤️ using Serverless Framework, TypeScript, and AWS**
