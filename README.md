# UniFace — Sistema de Face Check para Alunos

Aplicativo Android desenvolvido como Trabalho de Conclusão de Curso (TCC) para identificação facial de alunos em tempo real, integrando reconhecimento biométrico com dados acadêmicos.

---

## Visão Geral

O UniFace permite que alunos sejam identificados automaticamente pela câmera frontal do celular. Após o reconhecimento, o sistema exibe informações do aluno como nome, RA, curso, semestre, coordenador e as aulas do dia atual. Caso o reconhecimento facial falhe, o aluno pode se autenticar manualmente pelo RA.

---

## Arquitetura

O sistema é dividido em três camadas que se comunicam entre si:

```
┌─────────────────────┐
│   App Android       │  Kotlin · CameraX · ML Kit
│   (UniFace)         │
└────────┬────────────┘
         │ HTTP (Retrofit)
         ▼
┌─────────────────────┐
│   Backend Java      │  Spring Boot 4.0.3 · Porta 8080
│   (Spring Boot)     │
└────────┬────────────┘
         │ HTTP interno
         ▼
┌─────────────────────┐
│   Face Service      │  Python · FastAPI · DeepFace · Porta 8000
│   (Python)          │
└─────────────────────┘
```

---

## Stack Tecnológica

### App Android

| Tecnologia | Versão | Uso |
|---|---|---|
| Kotlin | 2.0.0 | Linguagem principal |
| Android SDK (compileSdk) | 35 (Android 15) | Target da compilação |
| Android SDK (minSdk) | 24 (Android 7.0) | Suporte mínimo |
| CameraX | 1.3.4 | Captura de câmera frontal em tempo real |
| ML Kit Face Detection | 16.1.7 | Detecção e validação facial local |
| Retrofit | 2.11.0 | Cliente HTTP para consumo da API REST |
| OkHttp | 4.12.0 | Camada de rede e logging de requisições |
| Coroutines | 1.8.1 | Programação assíncrona e não bloqueante |
| Glide | 4.16.0 | Carregamento de imagens (foto do aluno) |
| Gson | 2.11.0 | Serialização e desserialização de JSON |
| Material 3 | 1.12.0 | Componentes de UI (TextInputLayout, etc.) |
| ViewBinding | — | Acesso seguro às views do layout |
| ViewModel + StateFlow | 2.8.6 | Gerenciamento de estado da UI |
| Desugar JDK Libs | 2.1.2 | Suporte a java.time em APIs abaixo de 26 |

### Backend Java

| Tecnologia | Versão | Uso |
|---|---|---|
| Java | 17 | Linguagem principal |
| Spring Boot | 4.0.3 | Framework principal |
| Spring Security + OAuth2 | — | Autenticação e autorização |
| Spring Data JPA | — | Camada de persistência |
| Hibernate | 7.2.4 | ORM para mapeamento de entidades |
| PostgreSQL | 15 | Banco de dados relacional |
| MapStruct | 1.5.5 | Mapeamento entre entidades e DTOs |
| Lombok | 1.18.42 | Redução de boilerplate (getters, setters) |
| AWS SDK S3 | 2.25.0 | Upload de fotos dos alunos |
| Apache HttpClient 5 | 5.3 | Comunicação com o Face Service |
| Jackson | 2.17.0 | Serialização JSON |

### Face Service (Python)

| Tecnologia | Versão | Uso |
|---|---|---|
| Python | 3.x | Linguagem principal |
| FastAPI | — | Framework web para a API |
| DeepFace | — | Geração de embeddings faciais |
| Facenet | — | Modelo de reconhecimento facial (leve e preciso) |
| Pillow (PIL) | — | Processamento de imagens |
| NumPy | — | Operações com vetores de embedding |

### Infraestrutura

| Tecnologia | Versão | Uso |
|---|---|---|
| Docker | — | Containerização dos serviços |
| Docker Compose | 3.9 | Orquestração dos containers |
| LocalStack | 2.3.2 | Simulação do AWS S3 em ambiente local |
| Amazon/AWS CLI | — | Criação do bucket S3 no LocalStack |

---

## Funcionalidades do App

### 1. Tela de Login
- **Login Administrativo:** acesso via CPF e senha (credenciais fixas para o Reitor)
- **Login de Aluno:** acesso via nome completo e RA, validado no backend
- Design minimalista preto com campos de texto estilizados
- Toggle entre os dois modos de login na mesma tela

### 2. Tela de Câmera — Face Check
- Câmera frontal ativada automaticamente via **CameraX**
- Overlay visual oval indicando onde posicionar o rosto
- Feedback em tempo real com cores: branco (aguardando), amarelo (detectando), verde (validando)
- Barra de progresso em arco ao redor do oval durante a validação
- **Timeout de 30 segundos:** se não conseguir identificar, oferece alternativa

### 3. Detecção Facial — ML Kit
O ML Kit processa cada frame da câmera localmente no dispositivo (sem enviar ao servidor) e valida 6 critérios de qualidade antes de capturar:

| Critério | Descrição |
|---|---|
| Tamanho mínimo | Rosto deve ocupar ao menos 30% da largura do frame |
| Centralização | Rosto deve estar no centro da tela (tolerância de 20%) |
| Cabeça alinhada | Inclinação lateral (roll) máxima de 15° |
| Sem rotação | Rotação horizontal (yaw) máxima de 15° |
| Olhos abertos | Probabilidade mínima de 85% para cada olho |
| Expressão neutra | Probabilidade de sorriso abaixo de 60% |

O sistema acumula **10 frames consecutivos válidos** antes de capturar a foto, evitando imagens borradas ou de má qualidade.

### 4. Captura Automática e Envio ao Servidor
- Após validar os 10 frames, captura a foto automaticamente
- Converte o frame YUV_420_888 do CameraX para Bitmap via NV21
- Redimensiona para no máximo 640x640 pixels antes de enviar
- Comprime para JPEG com qualidade 85%
- Envia via `multipart/form-data` para `POST /api/face/match` no backend Java

### 5. Reconhecimento Facial no Backend
- O backend repassa a imagem para o **Face Service Python** via `POST /embedding`
- O Face Service usa **DeepFace com modelo Facenet** para gerar um vetor de 128 dimensões (embedding)
- O backend compara o embedding com os de todos os alunos cadastrados usando **distância euclidiana**
- Threshold de aceitação: distância menor que **10.0**
- Os embeddings dos alunos ficam em **cache em memória** (`ConcurrentHashMap`) para performance

### 6. Fallback por RA
Quando o reconhecimento facial falha (após 3 tentativas ou timeout de 30s):
- Aparece um card na tela perguntando "Deseja entrar com o RA?"
- Aluno digita o RA
- O sistema busca no backend via `GET /api/student/loginByRa?ra=`
- Se encontrado, segue para a tela de resultado normalmente
- Botão para voltar e tentar a câmera novamente

### 7. Tela de Resultado
Após identificação bem-sucedida (facial ou por RA):
- Foto circular do aluno (carregada do S3 via Glide)
- Nome completo, RA e email
- Curso, semestre atual (calculado automaticamente pelo backend) e coordenador
- **Aulas do dia atual** filtradas pelo dia da semana em tempo real
- Cada aula exibe: disciplina, professor, sala e horário (início–fim)
- Botão "Nova verificação" para voltar e identificar outro aluno

---

## Fluxo Completo do Sistema

```
Aluno posiciona o rosto
        ↓
ML Kit detecta e valida (local, no dispositivo)
        ↓
10 frames válidos acumulados
        ↓
Foto capturada e enviada → POST /api/face/match (Java :8080)
        ↓
Backend envia para → POST /embedding (Python :8000)
        ↓
DeepFace gera embedding (Facenet)
        ↓
Backend compara com cache de embeddings (distância euclidiana)
        ↓
Aluno identificado → retorna StudentResponseDto
        ↓
App busca aulas → GET /api/schedule/course/{courseId}
        ↓
Tela de resultado exibe dados completos do aluno
```

---

## Endpoints da API Utilizados pelo App

| Método | Endpoint | Descrição |
|---|---|---|
| POST | `/api/face/match` | Reconhecimento facial (multipart/form-data) |
| GET | `/api/schedule/course/{courseId}` | Aulas da turma do aluno |
| GET | `/api/student/login?name=&ra=` | Login do aluno por nome + RA |
| GET | `/api/student/loginByRa?ra=` | Fallback: login somente pelo RA |

---

## Estrutura do Projeto Android

```
app/src/main/
├── AndroidManifest.xml
├── java/com/tcc/facecheck/
│   ├── api/
│   │   └── ApiClient.kt          — Retrofit + endpoints da API
│   ├── model/
│   │   └── Models.kt             — Data classes + estados da UI
│   ├── ui/
│   │   ├── login/
│   │   │   └── LoginActivity.kt  — Tela de login (admin + aluno)
│   │   ├── camera/
│   │   │   ├── CameraActivity.kt     — Tela principal da câmera
│   │   │   ├── CameraViewModel.kt    — Lógica: ML Kit, captura, API, timeout
│   │   │   └── FaceOverlayView.kt    — View customizada do oval de feedback
│   │   └── result/
│   │       ├── ResultActivity.kt     — Tela de dados do aluno
│   │       └── ScheduleAdapter.kt    — RecyclerView das aulas do dia
│   └── utils/
│       ├── FaceQualityValidator.kt   — 6 critérios de validação de qualidade
│       ├── ImageUtils.kt             — Conversão YUV→Bitmap→JPEG→Multipart
│       └── ScheduleUtils.kt          — Filtragem de aulas por dia da semana
└── res/
    ├── layout/
    │   ├── activity_login.xml
    │   ├── activity_camera.xml
    │   ├── activity_result.xml
    │   └── item_schedule.xml
    ├── drawable/
    │   ├── bg_btn_outline_black.xml
    │   ├── bg_btn_outline_white.xml
    │   ├── bg_btn_white_filled.xml
    │   ├── bg_photo_circle.xml
    │   └── ic_person_placeholder.xml
    ├── values/
    │   ├── colors.xml
    │   ├── strings.xml
    │   └── themes.xml
    └── xml/
        └── network_security_config.xml
```

---

## Configuração para Desenvolvimento

### Pré-requisitos
- Android Studio Hedgehog ou superior
- JDK 17
- Docker Desktop
- Dispositivo físico Android 7.0+ ou emulador API 24+

### Configuração do IP

O app se comunica com o servidor via rede Wi-Fi local. Antes de rodar, atualize o IP da sua máquina em dois arquivos:

**`ApiClient.kt`:**
```kotlin
private const val BASE_URL = "http://SEU_IP:8080/"
```

**`network_security_config.xml`:**
```xml
<domain includeSubdomains="true">SEU_IP</domain>
```

Para encontrar o IP no Windows:
```bash
ipconfig
# Procure: Endereço IPv4 da interface Wi-Fi
```

### Subindo os Serviços

```bash
# Na pasta do projeto do backend
docker compose up -d

# Verificar se todos os containers estão saudáveis
docker ps
```

Containers necessários:
- `postgres-db` — banco de dados
- `face-service` — serviço Python de reconhecimento
- `localstack` — simulação do S3
- `java-app` — backend Spring Boot

### Cadastrando um Aluno (via Postman)

Antes de testar o reconhecimento, cadastre os dados na ordem:

1. `POST /api/coordinator` — coordenador
2. `POST /api/course` — curso
3. `POST /api/teacher` — professor
4. `POST /api/lesson` — disciplina
5. `POST /api/courseClass` — turma
6. `POST /api/schedule` — horário da aula
7. `POST /api/student` (form-data com foto) — aluno

---

## Permissões Android

```xml
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.INTERNET" />
```

---

## Autores

Desenvolvido como TCC — Faculdade Einstein  
Backend Java: Vitor Hugo André Pinto Ré
App Mobile: Vitor Antiqueira dos Santos
App Android (UniFace): desenvolvido com Kotlin, CameraX e ML Kit
