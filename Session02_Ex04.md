1. build.gradle
plugins {
    id 'java'
    id 'org.springframework.boot' version '4.0.0'
    id 'io.spring.dependency-management' version '1.1.7'
}


group = 'com.example'
version = '0.0.1-SNAPSHOT'


java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}


repositories {
    mavenCentral()
}


dependencies {
    // Spring AI BOM
    implementation platform('org.springframework.ai:spring-ai-bom:2.0.0')


    // Ollama Local
    implementation 'org.springframework.ai:spring-ai-starter-model-ollama'


    // OpenAI-compatible API, dùng để gọi OpenRouter
    implementation 'org.springframework.ai:spring-ai-starter-model-openai'


    // Spring Boot
    implementation 'org.springframework.boot:spring-boot-starter-web'


    testImplementation 'org.springframework.boot:spring-boot-starter-test'
}


tasks.named('test') {
    useJUnitPlatform()
}

Spring AI chính thức hiện sử dụng spring-ai-starter-model-ollama cho Ollama và spring-ai-starter-model-openai cho OpenAI/OpenAI-compatible API.

2. application-local.properties

Đặt tại:

src/main/resources/application-local.properties

Nội dung:

# Chọn Ollama làm Chat Model
spring.ai.model.chat=ollama


# Ollama chạy local
spring.ai.ollama.base-url=http://localhost:11434


# Model sử dụng
spring.ai.ollama.chat.model=qwen2.5-coder:7b

spring.ai.ollama.base-url mặc định cũng là http://localhost:11434, nhưng khai báo rõ sẽ dễ đọc cấu hình hơn. Spring AI 2.0 sử dụng spring.ai.model.chat=ollama để lựa chọn Ollama khi nhiều model starter cùng tồn tại.

Trước khi chạy ứng dụng, cần bảo đảm Ollama có model:

ollama pull qwen2.5-coder:7b

Sau đó có thể kiểm tra:

ollama list
3. application-cloud.properties

Đặt tại:

src/main/resources/application-cloud.properties

Nội dung:

# Chọn OpenAI-compatible Chat Model
spring.ai.model.chat=openai


# OpenRouter cung cấp API tương thích OpenAI
spring.ai.openai.base-url=https://openrouter.ai/api/v1


# API Key lấy từ biến môi trường
spring.ai.openai.api-key=${OPENROUTER_API_KEY}


# Model trên OpenRouter
spring.ai.openai.chat.model=google/gemini-2.5-flash

Spring AI cho phép thay đổi spring.ai.openai.base-url, vì vậy OpenAI starter có thể được dùng với những dịch vụ cung cấp API tương thích OpenAI. API key cũng có thể lấy trực tiếp từ environment variable bằng ${...} thay vì hard-code trong source code.

Như vậy không nên viết:

spring.ai.openai.api-key=sk-or-v1-xxxxxxxx

mà dùng:

spring.ai.openai.api-key=${OPENROUTER_API_KEY}
4. application.properties

Đặt tại:

src/main/resources/application.properties

Nội dung:

# Mặc định chạy Ollama local
spring.profiles.active=local

Khi không truyền profile nào khác, Spring Boot sẽ load:

application.properties
        ↓
spring.profiles.active=local
        ↓
application-local.properties
        ↓
Ollama
        ↓
qwen2.5-coder:7b
Cấu trúc cuối cùng
src/
└── main/
    └── resources/
        ├── application.properties
        ├── application-local.properties
        └── application-cloud.properties

Cách hoạt động:

                 Spring Boot
                      │
              spring.profiles.active
                 ┌────┴────┐
                 │         │
               local      cloud
                 │         │
              Ollama     OpenAI Starter
                 │         │
         localhost:11434   OpenRouter
                 │         │
     qwen2.5-coder:7b      google/
                        gemini-2.5-flash
5. Chạy profile cloud bằng CLI

Trước tiên thiết lập API key.

Windows CMD:

set OPENROUTER_API_KEY=your_openrouter_api_key

Sau đó:

gradlew bootRun --args="--spring.profiles.active=cloud"

Nếu dùng PowerShell:

$env:OPENROUTER_API_KEY="your_openrouter_api_key"


./gradlew bootRun --args="--spring.profiles.active=cloud"

Linux/macOS:

export OPENROUTER_API_KEY=your_openrouter_api_key


./gradlew bootRun --args="--spring.profiles.active=cloud"

Nếu ứng dụng đã build thành JAR thì có thể chạy:

java -jar build/libs/your-app.jar --spring.profiles.active=cloud

Khi đó giá trị cloud truyền từ CLI sẽ ghi đè profile mặc định local, và Spring AI sẽ sử dụng OpenAI starter để kết nối tới OpenRouter. Spring AI 2.0 hiện hỗ trợ Spring Boot 4.0.x/4.1.x.

Tóm lại: local → Ollama + qwen2.5-coder:7b; cloud → OpenRouter + google/gemini-2.5-flash; API key nằm trong biến môi trường OPENROUTER_API_KEY, không xuất hiện trong source code.