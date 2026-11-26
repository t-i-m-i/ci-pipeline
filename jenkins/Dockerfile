# A Jenkins server that can build the Node project and talk to Docker.
FROM jenkins/jenkins:lts-jdk21

USER root
# Tools the pipeline needs on the "agent" (here the controller does the work itself). libatomic1 is a Node runtime dependency.
COPY --from=node:26-slim /usr/local/bin/node /usr/local/bin/node
COPY --from=node:26-slim /usr/local/lib/node_modules /usr/local/lib/node_modules
RUN ln -s /usr/local/lib/node_modules/npm/bin/npm-cli.js /usr/local/bin/npm \
 && ln -s /usr/local/lib/node_modules/npm/bin/npx-cli.js /usr/local/bin/npx
# Only the Docker CLI: it talks to the host's Docker daemon through the mounted socket.
COPY --from=docker:cli /usr/local/bin/docker /usr/local/bin/docker
RUN apt-get update && apt-get install -y --no-install-recommends curl libatomic1 && rm -rf /var/lib/apt/lists/* \
 && git config --system --add safe.directory '*'   # the repo is mounted from the host, owned by another user

USER jenkins
COPY plugins.txt /usr/share/jenkins/ref/plugins.txt
RUN jenkins-plugin-cli --plugin-file /usr/share/jenkins/ref/plugins.txt
COPY casc.yaml /usr/share/jenkins/casc.yaml
# Skip the first-run wizard: everything is configured from casc.yaml.
# ALLOW_LOCAL_CHECKOUT: the Git plugin refuses file:// repos by default; we build a mounted local repo on purpose.
ENV CASC_JENKINS_CONFIG=/usr/share/jenkins/casc.yaml \
    JAVA_OPTS="-Djenkins.install.runSetupWizard=false -Dhudson.plugins.git.GitSCM.ALLOW_LOCAL_CHECKOUT=true"
