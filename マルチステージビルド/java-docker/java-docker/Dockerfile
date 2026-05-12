# ビルドステージ
FROM eclipse-temurin:21-jdk AS builder

WORKDIR /app

COPY src/App.java ./src/App.java

RUN javac --add-modules jdk.httpserver -d out src/App.java

# 実行用ステージ（ここが最終的なイメージになる）
FROM eclipse-temurin:21-jre

WORKDIR /app

COPY --from=builder /app/out .

RUN useradd -m appuser && chown -R appuser:appuser /app

USER appuser

EXPOSE 8080

CMD ["java", "--add-modules", "jdk.httpserver", "App"]