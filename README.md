# minecraft-java-admin

A Minecraft Java Edition Admin Web App — forked from [crispy-octo-waffle](https://github.com/linkslice/crispy-octo-waffle).

Assumes you have Jenkins and Ansible with a Docker host running a Minecraft Java Edition server via [itzg/docker-minecraft-server](https://github.com/itzg/docker-minecraft-server).

Item list sourced from PrismarineJS minecraft-data (Java Edition 1.21.11).

## Usage

```
docker run -p 5001:5001 \
  -e JENKINS_URL=http://<your.jenkins.host>:8080 \
  -e JENKINS_JOB_ITEMS="Java-Items" \
  -e JENKINS_JOB_TELEPORT="Java-Teleport" \
  -e JENKINS_USER="<username>" \
  -e JENKINS_TOKEN="<your token>" \
  linkslice/minecraft-java-admin
```
