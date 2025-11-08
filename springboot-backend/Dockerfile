##### Dockerfile #####

# Stage 1: Build với Maven
FROM maven:3.8.3-openjdk-17 as build
WORKDIR /app
COPY . .
RUN mvn clean package -DskipTests

# Stage 2: Runtime
FROM eclipse-temurin:17.0.8.1_1-jre-ubi9-minimal
# Cập nhật timezone
RUN unlink /etc/localtime && ln -s /usr/share/zoneinfo/Asia/Ho_Chi_Minh /etc/localtime

# Copy file JAR từ stage build
COPY --from=build /app/target/springboot-backend-0.0.1-SNAPSHOT.jar /run/backend.jar

# Mở cổng ứng dụng
EXPOSE 8080

# Thiết lập biến môi trường và ENTRYPOINT
ENV JAVA_OPTIONS="-Xmx2048m -Xms256m"
ENTRYPOINT ["sh", "-c", "java $JAVA_OPTIONS -jar /run/backend.jar"]
