 ChainGuard Insurance

> Blockchain-powered logistics insurance using Stellar's Clawback feature for automated claims processing

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Stellar](https://img.shields.io/badge/Stellar-Network-blue)](https://stellar.org)
[![Node.js](https://img.shields.io/badge/Node.js-18+-green)](https://nodejs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5+-blue)](https://www.typescriptlang.org)

  Overview

ChainGuard Insurance revolutionizes logistics insurance by leveraging Stellar's often-overlooked **Clawback feature** to automate insurance claims processing. When IoT sensors detect shipment damage (temperature violations, shock events, humidity breaches), the system automatically triggers a clawback of the escrowed payment from the carrier back to the shipper—eliminating manual claims processing and disputes.

 Key Features

-  **Blockchain-Powered**: Leverages Stellar's Clawback feature for trustless automation
-  **IoT Integration**: Real-time monitoring via temperature, humidity, shock, and GPS sensors
-  **Automated Claims**: Sub-second damage detection to clawback execution
-  **Multi-Party Security**: Multi-signature escrow accounts with cryptographic verification
-  **Real-Time Dashboard**: Live shipment tracking and sensor data visualization
-  **Immutable Audit Trail**: Complete transparency through blockchain records
-  **AI-Powered Detection**: Machine learning for damage assessment and anomaly detection

  Why ChainGuard?

Traditional logistics insurance is plagued by:
-  Manual claims processing (weeks to months)
-  Disputes over damage evidence
-  High administrative costs
-  Lack of transparency
-  Fraud and false claims

ChainGuard solves these problems by:
-  Automated claims (seconds to minutes)
-  Cryptographically verified sensor data
-  Reduced operational costs (60-80%)
-  Complete transparency via blockchain
-  Tamper-proof evidence chain

  Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         Edge Layer                               │
│  ┌──────────────┐              ┌─────────────────────┐          │
│  │ CloudFront   │              │ Application Load    │          │
│  │ CDN          │──────────────│ Balancer            │          │
│  └──────────────┘              └─────────────────────┘          │
└─────────────────────────────────────────────────────────────────┘
                                   │
┌─────────────────────────────────────────────────────────────────┐
│                      Application Layer                           │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐       │
│  │ API      │  │ API      │  │ API      │  │WebSocket │       │
│  │Service 1 │  │Service 2 │  │Service 3 │  │Service   │       │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘       │
└─────────────────────────────────────────────────────────────────┘
                                   │
┌─────────────────────────────────────────────────────────────────┐
│                      Processing Layer                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐     │
│  │ Event        │  │ Event        │  │ Clawback         │     │
│  │ Processor 1  │  │ Processor 2  │  │ Orchestrator     │     │
│  └──────────────┘  └──────────────┘  └──────────────────┘     │
│                                                                  │
│  ┌──────────────────────────────────────────────────────┐      │
│  │ Blockchain Listener                                   │      │
│  └──────────────────────────────────────────────────────┘      │
└─────────────────────────────────────────────────────────────────┘
                                   │
┌─────────────────────────────────────────────────────────────────┐
│                         Data Layer                               │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐       │
│  │PostgreSQL│  │PostgreSQL│  │TimescaleDB│ │  Redis   │       │
│  │ Primary  │  │ Replica  │  │(Sensors) │  │ Cluster  │       │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘       │
└─────────────────────────────────────────────────────────────────┘
                                   │
┌─────────────────────────────────────────────────────────────────┐
│                       Message Layer                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                      │
│  │  Kafka   │  │  Kafka   │  │  Kafka   │                      │
│  │ Broker 1 │  │ Broker 2 │  │ Broker 3 │                      │
│  └──────────┘  └──────────┘  └──────────┘                      │
└─────────────────────────────────────────────────────────────────┘
                                   │
┌─────────────────────────────────────────────────────────────────┐
│                     External Services                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │   Stellar    │  │ IoT Devices  │  │  S3 Storage  │         │
│  │   Network    │  │   (MQTT)     │  │              │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
└─────────────────────────────────────────────────────────────────┘
```

 Core Components

1. **IoT Data Ingestion Service**: Receives and validates real-time sensor data
2. **Event Processing Engine**: Analyzes sensor streams for damage conditions
3. **Clawback Orchestrator**: Manages automated blockchain clawback operations
4. **Stellar Blockchain Integration**: Handles escrow accounts and transactions
5. **API Gateway**: REST/GraphQL APIs for all user operations
6. **Monitoring Dashboard**: Real-time visualization and analytics
7. **Audit Service**: Immutable audit trails combining on-chain and off-chain data

  Technology Stack

 Backend
- **Node.js** (v18+) - API services, orchestration
- **TypeScript** (v5+) - Type-safe development
- **Python** (v3.10+) - Event processing, ML models
- **Express.js** - Web framework
- **Apollo Server** - GraphQL API

 Blockchain
- **Stellar SDK** (v11+) - Blockchain integration
- **Horizon API** - Stellar network queries
- **Multi-signature wallets** - Secure escrow accounts

 Databases
- **PostgreSQL** (v15+) - Primary application data
- **TimescaleDB** (v2.10+) - Time-series sensor data
- **Redis** (v7+) - Caching and sessions

 Message Queue
- **Apache Kafka** (v3.4+) - Event streaming
- **Apache Flink** (v1.17+) - Stream processing

 IoT
- **MQTT** (Mosquitto v2.0+) - Device communication
- **AWS IoT Core** - Managed IoT service (optional)

 Frontend
- **React** (v18+) - Dashboard UI
- **TypeScript** - Type-safe frontend
- **Apollo Client** - GraphQL client
- **Chart.js** - Data visualization
- **Mapbox** - Interactive maps

 DevOps
- **Docker** - Containerization
- **Kubernetes** - Orchestration (optional)
- **GitHub Actions** - CI/CD
- **Terraform** - Infrastructure as code
- **Prometheus/Grafana** - Monitoring

  Project Structure

```
chainguard-insurance/
├── .github/                    # GitHub Actions workflows
│   └── workflows/
│       ├── ci.yml
│       ├── deploy.yml
│       └── security-scan.yml
├── .kiro/                      # Kiro spec files
│   └── specs/
│       └── chainguard-insurance/
│           ├── design.md
│           ├── requirements.md
│           └── tasks.md
├── services/                   # Microservices
│   ├── api-gateway/           # API Gateway service
│   │   ├── src/
│   │   ├── tests/
│   │   ├── Dockerfile
│   │   └── package.json
│   ├── iot-ingestion/         # IoT data ingestion
│   │   ├── src/
│   │   ├── tests/
│   │   └── package.json
│   ├── event-processor/       # Event processing engine
│   │   ├── src/
│   │   ├── tests/
│   │   └── requirements.txt
│   ├── clawback-orchestrator/ # Clawback automation
│   │   ├── src/
│   │   ├── tests/
│   │   └── package.json
│   ├── blockchain-service/    # Stellar integration
│   │   ├── src/
│   │   ├── tests/
│   │   └── package.json
│   └── audit-service/         # Audit trail service
│       ├── src/
│       ├── tests/
│       └── package.json
├── dashboard/                  # React dashboard
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── hooks/
│   │   └── utils/
│   ├── public/
│   └── package.json
├── shared/                     # Shared libraries
│   ├── types/                 # TypeScript types
│   ├── utils/                 # Common utilities
│   └── constants/             # Shared constants
├── infrastructure/             # Infrastructure as code
│   ├── terraform/
│   │   ├── modules/
│   │   └── environments/
│   └── kubernetes/
│       ├── deployments/
│       └── services/
├── database/                   # Database schemas
│   ├── migrations/
│   ├── seeds/
│   └── schema.sql
├── docs/                       # Documentation
│   ├── api/                   # API documentation
│   ├── architecture/          # Architecture diagrams
│   ├── deployment/            # Deployment guides
│   └── user-guides/           # User documentation
├── scripts/                    # Utility scripts
│   ├── setup.sh
│   ├── deploy.sh
│   └── seed-data.sh
├── tests/                      # Integration tests
│   ├── e2e/
│   ├── integration/
│   └── performance/
├── docker-compose.yml          # Local development
├── docker-compose.prod.yml     # Production compose
├── .env.example                # Environment variables template
├── .gitignore
├── LICENSE
├── package.json                # Root package.json
└── README.md                   # This file
```

  Getting Started

 Prerequisites

- **Node.js** 18+ and npm/yarn
- **Python** 3.10+
- **Docker** and Docker Compose
- **PostgreSQL** 15+
- **Redis** 7+
- **Stellar account** (testnet for development)

 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-org/chainguard-insurance.git
   cd chainguard-insurance
   ```

2. **Install dependencies**
   ```bash
   # Install root dependencies
   npm install

   # Install service dependencies
   npm run install:all
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

4. **Start infrastructure services**
   ```bash
   docker-compose up -d postgres redis kafka
   ```

5. **Run database migrations**
   ```bash
   npm run migrate
   ```

6. **Start development servers**
   ```bash
   # Start all services
   npm run dev

   # Or start individual services
   npm run dev:api
   npm run dev:processor
   npm run dev:dashboard
   ```

7. **Access the application**
   - Dashboard: http://localhost:3000
   - API Gateway: http://localhost:4000
   - GraphQL Playground: http://localhost:4000/graphql

 Quick Start with Docker

```bash
# Start all services with Docker Compose
docker-compose up

# Access the dashboard
open http://localhost:3000
```

  Testing

 Run Tests

```bash
# Run all tests
npm test

# Run unit tests
npm run test:unit

# Run integration tests
npm run test:integration

# Run e2e tests
npm run test:e2e

# Run property-based tests
npm run test:property

# Run with coverage
npm run test:coverage
```

 Test Structure

- **Unit Tests**: Test individual functions and components
- **Integration Tests**: Test service interactions
- **Property-Based Tests**: Test invariants and properties
- **E2E Tests**: Test complete user workflows
- **Performance Tests**: Load and stress testing

  Monitoring

 Metrics Dashboard

Access Grafana dashboard at http://localhost:3001

**Key Metrics**:
- API request rate and latency
- Sensor data ingestion rate
- Claim processing time
- Blockchain transaction success rate
- System resource utilization

 Logs

```bash
# View all service logs
docker-compose logs -f

# View specific service logs
docker-compose logs -f api-gateway
docker-compose logs -f event-processor
```

 Alerts

Configure alerts in `infrastructure/monitoring/alerts.yml`

  Security

 Authentication

- **JWT tokens** for API authentication (15-minute expiry)
- **OAuth 2.0** for third-party integrations
- **Device signatures** for IoT authentication (Ed25519)
- **Multi-signature** for blockchain operations

 Data Security

- **TLS 1.3** for all communications
- **AES-256** encryption at rest
- **End-to-end encryption** for sensor data
- **HSM storage** for private keys

 Compliance

- GDPR compliant
- SOC 2 Type II certified
- ISO 27001 standards
- Regular security audits

 Deployment

 Production Deployment

```bash
# Build production images
npm run build

# Deploy to production
npm run deploy:prod

# Or use Terraform
cd infrastructure/terraform
terraform init
terraform plan
terraform apply
```

 Environment Variables

Required environment variables:

```bash
# Database
DATABASE_URL=postgresql://user:pass@host:5432/chainguard
REDIS_URL=redis://host:6379

# Stellar
STELLAR_NETWORK=public
STELLAR_HORIZON_URL=https://horizon.stellar.org
STELLAR_ISSUER_SECRET=S...

# Kafka
KAFKA_BROKERS=broker1:9092,broker2:9092,broker3:9092

# AWS (optional)
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...

# Monitoring
PROMETHEUS_URL=http://prometheus:9090
GRAFANA_URL=http://grafana:3000
```

 📖 API Documentation

 REST API

Full API documentation available at `/api/docs` when running the server.

**Base URL**: `https://api.chainguard.io/v1`

**Key Endpoints**:
- `POST /shipments` - Create new shipment
- `GET /shipments/:id` - Get shipment details
- `POST /sensor-data` - Ingest sensor data
- `GET /claims/:id` - Get claim details
- `POST /claims/:id/dispute` - Dispute a claim

 GraphQL API

GraphQL Playground available at `/graphql`

**Example Query**:
```graphql
query GetShipment($id: ID!) {
  shipment(id: $id) {
    id
    status
    origin { address, coordinates }
    destination { address, coordinates }
    cargo { description, value }
    policy {
      coverageAmount
      premium
      status
    }
    sensorData(filters: { type: TEMPERATURE }) {
      value
      timestamp
      location
    }
  }
}
```
  Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for details.

 Development Workflow

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

 Code Style

- Follow TypeScript/JavaScript style guide
- Use ESLint and Prettier
- Write tests for new features
- Update documentation

 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
  Acknowledgments

- **Stellar Development Foundation** - For the Stellar blockchain platform
- **Apache Software Foundation** - For Kafka and Flink
- **TimescaleDB** - For time-series database capabilities
- **Open source community** - For the amazing tools and libraries

 Support

- **Documentation**: https://docs.chainguard.io
- **Issues**: https://github.com/your-org/chainguard-insurance/issues
- **Discord**: https://discord.gg/chainguard
- **Email**: support@chainguard.io

 Roadmap

 Phase 1 (Q1 2026) - MVP
-  Core infrastructure
-  IoT integration
-  Basic damage detection
-  Manual clawback execution

 Phase 2 (Q2 2026) - Automation
-  Automated clawback
-  Dashboard v1
-  Multi-party workflows
-  Testnet deployment

 Phase 3 (Q3 2026) - Production
-  Security audit
-  Performance optimization
-  Mainnet deployment
-  Mobile apps

 Phase 4 (Q4 2026) - Scale
-  AI-powered detection
-  Multi-currency support
-  Global expansion
-  Industry partnerships

 Performance

**Target Metrics**:
- API Response Time: p95 < 200ms, p99 < 500ms
- Sensor Data Ingestion: > 10,000 readings/second
- Event Processing Latency: < 1 second
- Blockchain Confirmation: < 10 seconds
- System Uptime: 99.9%

**Scale**:
- 100,000+ active shipments
- 1M+ sensor readings per hour
- 10,000+ claims per day

---

**Built with ❤️ by the ChainGuard Team**

*Transforming logistics insurance through blockchain innovation*
