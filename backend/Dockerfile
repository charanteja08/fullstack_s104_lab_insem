# Dockerfile
# Use Maven with JDK 21
FROM maven:3.9-eclipse-temurin-21

# Set working directory
WORKDIR /app

# Copy all project files
COPY . .

# Build the project (skip tests for faster build)
RUN mvn clean package -DskipTests

# Expose Spring Boot port
EXPOSE 8081

# Run Spring Boot app (update JAR name if needed)
CMD ["java", "-jar", "target/carrental-0.0.1-SNAPSHOT.jar"]
