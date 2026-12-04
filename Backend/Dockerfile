FROM maven:3.9.9-eclipse-temurin-17

# Install Python 3 and pip for FastAPI backend
RUN apt-get update && apt-get install -y --no-install-recommends \
    python3 \
    python3-pip \
    python3-venv \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Install Python dependencies
COPY requirements.txt .
RUN pip3 install --no-cache-dir --break-system-packages -r requirements.txt

# Copy backend source
COPY . .

# Pre-warm Maven local repository (~/.m2) so JUnit 5, Mockito, JaCoCo, and PITest
# are cached inside the image instead of downloading on the first Run Tests request.
RUN python3 -c "import os, tempfile, subprocess; from app.engines.maven_runner import generate_pom_xml; d = tempfile.mkdtemp(); open(os.path.join(d, 'pom.xml'), 'w').write(generate_pom_xml(with_jacoco=True)); subprocess.run(['mvn', 'dependency:go-offline', 'test-compile', '-B', '--no-transfer-progress'], cwd=d, check=False)" \
    && mvn dependency:get -Dartifact=org.pitest:pitest-maven:1.15.8 -B --no-transfer-progress || true

# Ensure temp workspace directory exists
RUN mkdir -p /app/temp

EXPOSE 8000

CMD ["sh", "-c", "uvicorn app.main:app --host 0.0.0.0 --port ${PORT:-8000}"]
