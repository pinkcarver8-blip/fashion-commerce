# 백엔드 이미지. 이미지는 판 번호 + 지문으로 고정(A5-12). Gradle은 wrapper의 배포본 지문과 잠금 파일대로 받는다.
FROM eclipse-temurin:21.0.13.1_2-jdk-noble@sha256:43151467884a80872f6b3683c08969a8d07188ce3d0c357da52bb7e931c350c1 AS build
WORKDIR /src
COPY gradlew settings.gradle build.gradle gradle.lockfile buildscript-gradle.lockfile lombok.config ./
COPY gradle gradle
RUN chmod +x gradlew && ./gradlew --no-daemon --quiet dependencies > /dev/null
COPY src src
# 시험은 CI가 돌린다(R0-08). 이미지 빌드에서는 실행 파일만 만든다.
RUN ./gradlew --no-daemon --quiet bootJar -x test

FROM eclipse-temurin:21.0.13.1_2-jre-noble@sha256:d8c4be3c3bfbb003cf84ce7ad32dd73533cee8f21bd8a0a1f9a38eaddcdfd443
RUN useradd --system --uid 10001 --no-create-home app
WORKDIR /app
COPY --from=build /src/build/libs/commerce-0.0.1-SNAPSHOT.jar app.jar
USER app
# 시간대는 UTC로 고정한다(ADR-010). 확인 시험은 R0-08.
ENV TZ=UTC
ENV JAVA_TOOL_OPTIONS="-Duser.timezone=UTC"
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
