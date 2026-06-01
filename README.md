# Pipeline React Native

Pipeline CI/CD para aplicações React Native Android utilizando GitHub Actions, Firebase App Distribution e automação completa do processo de build, assinatura e distribuição de APKs.

## Visão Geral

Este projeto implementa uma pipeline de Integração Contínua e Entrega Contínua (CI/CD) para aplicações React Native Android.

O fluxo automatiza todo o processo de geração de builds, configuração do ambiente Android, gerenciamento de certificados, assinatura da aplicação, distribuição para equipes de testes e versionamento automatizado através do GitHub Actions.

A solução foi desenvolvida para reduzir atividades manuais, aumentar a confiabilidade das entregas e acelerar ciclos de desenvolvimento mobile.

## Recursos

* GitHub Actions
* React Native Support
* Android Build Automation
* Firebase App Distribution
* APK Release Generation
* Automatic Code Signing
* Secret Management
* Android SDK Setup
* Release Management
* Artifact Distribution

## Arquitetura

```text
Source Code
      │
      ▼
GitHub Actions
      │
      ▼
Environment Setup
      │
      ▼
Android SDK Installation
      │
      ▼
Dependencies Installation
      │
      ▼
APK Build
      │
      ▼
Code Signing
      │
      ▼
Firebase Distribution
      │
      ▼
Release Management
```

## Tecnologias Utilizadas

* GitHub Actions
* React Native
* Android SDK
* OpenJDK 8
* NodeJS 14
* Yarn
* Firebase App Distribution

## Estrutura do Projeto

```text
.
├── .github/
│   └── workflows/
│       ├── actions-android-build-01.yml
│       └── actions-android-build-02.yml
├── android/
├── releases/
├── package.json
└── README.md
```

## Workflow Triggers

### Branch Build Pipeline

```yaml
on:
  push:
    branches:
      - branch-android-build
```

### Production Pipeline

```yaml
on:
  push:
    branches:
      - master
```

### Manual Execution

```yaml
workflow_dispatch:
```

## Build Environment

A pipeline configura automaticamente:

* Ubuntu Latest
* OpenJDK 8
* Android SDK
* NodeJS 14
* Yarn
* Android Build Tools

## Required Secrets

Configure os seguintes secrets no GitHub:

```text
URL_CERTIFICATE

MYAPP_RELEASE_STORE_FILE
MYAPP_RELEASE_KEY_ALIAS
MYAPP_RELEASE_STORE_PASSWORD
MYAPP_RELEASE_KEY_PASSWORD

RELEASE_ID_FIREBASE
RELEASE_TOKEN_FIREBASE

RELEASE_TOKEN_GIT
```

## Checkout Repository

```yaml
uses: actions/checkout@v2
```

## Install Dependencies

```bash
sudo apt-get update
sudo apt-get upgrade -y

sudo apt-get install \
openjdk-8-jdk \
cmake \
curl \
unzip \
ssh \
wget
```

## Install NodeJS

```bash
curl -sL https://deb.nodesource.com/setup_14.x | bash -

apt-get install nodejs
```

## Install Yarn

```bash
npm install --global yarn
```

## Download Android SDK

```bash
wget https://dl.google.com/android/repository/sdk-tools-linux-4333796.zip

unzip sdk-tools-linux-4333796.zip
```

## Configure Android SDK

```bash
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64

export ANDROID_HOME=/usr/lib/android-sdk
```

## Configure Application Signature

The pipeline supports:

### External Keystore

```bash
wget <certificate-url>
```

### Automatic Keystore Generation

```bash
keytool -genkey \
-keystore app.keystore \
-alias app \
-keyalg RSA \
-keysize 4096
```

## Configure Gradle Properties

```properties
MYAPP_RELEASE_STORE_FILE=
MYAPP_RELEASE_KEY_ALIAS=
MYAPP_RELEASE_STORE_PASSWORD=
MYAPP_RELEASE_KEY_PASSWORD=
```

## Install Project Dependencies

```bash
yarn install
```

Alternative:

```bash
npm install
```

## Generate Release APK

```bash
yarn release-apk
```

Generated artifact:

```text
android/app/build/outputs/apk/release/app-release.apk
```

## Firebase App Distribution

The generated APK is automatically distributed through Firebase App Distribution.

### Development Groups

```text
developer
quality-assurance
workflows-homolog
```

### QA Group

```text
QA
```

## Release Management

The pipeline supports automated version control of generated releases.

Example:

```bash
git add releases/

git commit -m "App v.<date>.<time>"
```

Automatic push:

```bash
git push
```

## Pipeline Stages

```text
1. Checkout Source Code
2. Configure Timezone
3. Install Dependencies
4. Install Android SDK
5. Configure Environment
6. Configure Code Signing
7. Install Project Packages
8. Generate APK
9. Upload Firebase
10. Publish Release
11. Push Changes
```

## Benefits

* Fully automated Android builds
* Automatic APK signing
* Firebase integration
* Faster delivery cycles
* Reduced manual operations
* Consistent build environments
* Centralized secret management
* Automated release distribution

## Use Cases

* React Native Applications
* Android Applications
* Internal Testing
* QA Distribution
* Homologation Environments
* Continuous Delivery
* Mobile DevOps Pipelines

## Security Best Practices

* Never commit keystore files
* Never expose passwords in workflows
* Store credentials using GitHub Secrets
* Rotate Firebase tokens periodically
* Restrict repository permissions
* Separate production and homologation environments
* Use dedicated signing certificates

## Contribuição

Contribuições, correções e melhorias são bem-vindas.

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Open a Pull Request

## Licença

Este projeto está disponível sob a licença definida pelo mantenedor do repositório.
