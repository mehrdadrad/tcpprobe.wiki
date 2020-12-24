You can run this demo through docker-compose and customize it with your targets quickly.
> prerequisite: [Docker](https://docs.docker.com/get-docker/) and [Docker Compose](https://docs.docker.com/compose/install/)

1. Clone the tcpprobe repo from github.
```
git clone https://github.com/mehrdadrad/tcpprobe.git
```
2. Change the directory like below:
```
cd scripts/grafana
```
3. You can add your targets by editing the docker-compose.yml under tcpprobe service (optional)
```yaml
version: "3"
services:
  tcpprobe:
    image: mehrdadrad/tcpprobe:latest
    hostname: tcpprobe
    ports:
      - "8081:8081"
      - "8082:8082"
    entrypoint:
      ["tcpprobe", "-i", "20s", "https://www.google.com", "https://github.com"]
```
4. run the demo by below command:
```
docker-compose up -d
```
5. Open your browser and visit http://localhost:3000 through below credential:
> user: tcpprobe pass: tcpprobe

Now you need to click on the "TCPProbe demo" pre-provisioned dashboard.

_You can shutdown and clean up the demo by docker-compose down_
