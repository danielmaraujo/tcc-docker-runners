FROM ghcr.io/actions/actions-runner:latest

USER root

RUN apt-get update && apt-get install -y \
    ca-certificates \
    curl \
    gnupg \
    lsb-release \
    wget \
    && curl -fsSL https://download.docker.com/linux/ubuntu/gpg | gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg \
    && echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | tee /etc/apt/sources.list.d/docker.list > /dev/null \
    && apt-get update \
    && apt-get install -y docker-ce-cli \
    && wget -q https://archive.apache.org/dist/maven/maven-3/3.9.9/binaries/apache-maven-3.9.9-bin.tar.gz \
    && tar xzf apache-maven-3.9.9-bin.tar.gz -C /opt \
    && ln -s /opt/apache-maven-3.9.9 /opt/maven \
    && ln -s /opt/maven/bin/mvn /usr/local/bin/mvn \
    && rm apache-maven-3.9.5-bin.tar.gz \
    && rm -rf /var/lib/apt/lists/*

ENV MAVEN_HOME=/opt/maven

RUN mkdir -p /home/.m2/repository \
    && chown -R runner:runner /home/.m2 \
    && chmod -R 777 /home/.m2

USER runner

RUN echo '#!/bin/bash\n\
set -e\n\
sudo chmod 666 /var/run/docker.sock 2>/dev/null || true\n\
cd /home/runner\n\
RUNNER_NAME="docker-runner-$(date +%s)"\n\
./config.sh --url $GITHUB_REPO_URL --token $GITHUB_TOKEN --name $RUNNER_NAME --unattended --replace\n\
./run.sh' > /home/runner/start.sh && chmod +x /home/runner/start.sh

CMD ["/home/runner/start.sh"]
