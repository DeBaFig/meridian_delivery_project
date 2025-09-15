# 🚀 Meridian Delivery - Plataforma Descentralizada de Entregas

**Solução blockchain para revolucionar o mercado de entregas através da descentralização, transparência e automação de pagamentos.**

## 🎯 Visão Geral

Meridian Delivery é uma plataforma descentralizada construída na blockchain Stellar que resolve os principais problemas do mercado tradicional de entregas:

### ❌ Problemas Identificados

1. **Falta de Confiança**: Solicitantes temem pagar sem receber, transportadoras temem entregar sem ser pagas
2. **Centralização e Intermediários**: Plataformas centralizadas cobram altas taxas e podem atrasar processos
3. **Falta de Transparência**: Informações podem ser alteradas, falsificadas ou excluídas
4. **Atrasos nos Pagamentos**: Transportadoras podem esperar até 30 dias para receber

### ✅ Nossa Solução

- **Escrow Inteligente**: Contratos inteligentes garantem pagamentos seguros
- **Descentralização Total**: Sem intermediários, reduzindo custos e aumentando eficiência
- **Transparência Completa**: Todas as transações registradas na blockchain
- **Pagamentos Instantâneos**: Liberação automática após confirmação de entrega

## 🏗️ Arquitetura Técnica

### Smart Contracts (Rust/Soroban)

- **DeliveryEscrowContract**: Contrato principal para gestão de entregas
- Funcionalidades: criação, aceitação, rastreamento e pagamento de entregas
- Validações automáticas de regras de negócio
- Sistema de escrow nativo integrado

### Frontend (React + TypeScript)

- Interface moderna construída com Stellar Design System
- Duas interfaces principais: Solicitantes e Transportadores
- Integração nativa com carteiras Stellar
- Notificações em tempo real de transações

### Tecnologias Utilizadas

- ⚡️ Vite + React + TypeScript
- 🔗 Stellar SDK & Soroban
- 🎨 Stellar Design System
- 🔐 Stellar Wallet Kit
- 🧪 Stellar CLI para deployment

## 🚦 Como Funciona

### Para Solicitantes

1. **Conectar Carteira**: Integração com carteiras Stellar
2. **Criar Solicitação**: Definir origem, destino, descrição e valor
3. **Depósito Automático**: Valor fica em escrow no smart contract
4. **Acompanhar Entrega**: Transparência total do processo
5. **Liberação Automática**: Pagamento liberado após confirmação

### Para Transportadores

1. **Explorar Oportunidades**: Ver entregas disponíveis em tempo real
2. **Aceitar Trabalhos**: Comprometer-se com entregas específicas
3. **Atualizar Status**: Confirmar coleta, trânsito e entrega
4. **Receber Pagamento**: Liberação instantânea na blockchain

### Fluxo de Estados

```
Open → Accepted → PickedUp → InTransit → Delivered → Completed
```

## 💰 Economia do Token

- **Moeda**: XLM (Stellar Lumens)
- **Taxa**: 0% - sem intermediários
- **Escrow**: Depósito automático em smart contract
- **Liberação**: Instantânea após confirmação
- **Transparência**: Todas as transações auditáveis

## 🛠️ Requisitos Técnicos

Antes de começar, certifique-se de ter instalado:

- [Rust](https://www.rust-lang.org/tools/install) (para smart contracts)
- [Node.js](https://nodejs.org/en/download/package-manager) (v22+)
- [Stellar CLI](https://developers.stellar.org/docs/tools/cli/stellar-cli)
- [Git](https://git-scm.com/downloads)

## 🚀 Início Rápido

### 1. Clone e Configuração

```bash
git clone <repository-url>
cd meridian_delivery_project

# Instalar dependências
npm install
```

### 2. Configurar Ambiente

```bash
# Copiar arquivo de ambiente
cp .env.example .env

# Configurar variáveis necessárias no .env
```

### 3. Desenvolvimento Local

```bash
# Iniciar container Stellar local
stellar container start

# Compilar e desenvolver
npm run dev
```

### 4. Deploy dos Contratos

#### Testnet

```bash
# Compilar contratos
stellar contract build

# Deploy do contrato de entrega
stellar contract deploy \
  --wasm target/wasm32-unknown-unknown/release/delivery_escrow.wasm \
  --source <sua-chave-privada> \
  --network testnet

# Instalar contrato localmente
stellar contract install \
  --contract-id <contract-id> \
  --network testnet
```

#### Mainnet

```bash
# Deploy para produção
stellar contract deploy \
  --wasm target/wasm32-unknown-unknown/release/delivery_escrow.wasm \
  --source <sua-chave-privada> \
  --network mainnet
```

## 📁 Estrutura do Projeto

```
meridian_delivery_project/
├── contracts/
│   ├── delivery_escrow/         # Smart contract principal
│   │   ├── src/
│   │   │   ├── lib.rs          # Lógica do contrato
│   │   │   └── test.rs         # Testes unitários
│   │   └── Cargo.toml
│   ├── fungible-token-interface/ # Interface de tokens
│   └── nft-enumerable/          # Contratos auxiliares
├── src/
│   ├── components/              # Componentes React
│   ├── hooks/
│   │   ├── useWallet.ts        # Hook para carteira
│   │   └── useDeliveryContract.ts # Hook do contrato
│   ├── pages/
│   │   ├── Home.tsx            # Página dos solicitantes
│   │   └── Carriers.tsx        # Página dos transportadores
│   └── App.tsx                 # Aplicação principal
├── packages/                   # Clientes TypeScript gerados
├── target/                     # Artefatos de build
└── README.md                   # Esta documentação
```

## 🧪 Testes

### Smart Contracts

```bash
# Executar testes do contrato
cd contracts/delivery_escrow
cargo test
```

### Frontend

```bash
# Testes unitários
npm test

# Testes E2E
npm run test:e2e
```

## 🚢 Deploy e Produção

### Preparação

1. Configurar variáveis de ambiente para produção
2. Compilar contratos para otimização
3. Build da aplicação frontend

### Deploy Automatizado

```bash
# Script de deploy completo
./scripts/deploy.sh testnet
./scripts/deploy.sh mainnet
```

## 📈 Roadmap

### Fase 1: MVP ✅

- ✅ Smart contract básico de escrow
- ✅ Interface para solicitantes
- ✅ Interface para transportadores
- ✅ Integração com carteiras Stellar

### Fase 2: Expansão 🚧

- 🔄 Sistema de reputação
- 🔄 Integração com APIs de mapas
- 🔄 Notificações push
- 🔄 Sistema de disputa

### Fase 3: Escala 📋

- 📋 Multi-moedas (tokens personalizados)
- 📋 Integração com IoT para rastreamento
- 📋 Marketplace de transportadores
- 📋 API pública para terceiros

## 🤝 Contribuindo

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📄 Licença

Distribuído sob a licença Apache 2.0. Veja `LICENSE` para mais informações.

## 🏆 Hackathon Submission

Este projeto foi desenvolvido para demonstrar como a blockchain Stellar pode revolucionar o mercado de entregas através de:

- **Descentralização**: Eliminação de intermediários
- **Transparência**: Auditabilidade completa
- **Automação**: Contratos inteligentes para pagamentos
- **Eficiência**: Redução de custos e tempo

### Diferenciais Técnicos

- Uso nativo do ecossistema Stellar
- Smart contracts em Rust/Soroban
- Interface moderna e responsiva
- Integração com carteiras existentes
- Sistema de escrow robusto

---

**Meridian Delivery** - Transformando entregas através da blockchain 🚀
