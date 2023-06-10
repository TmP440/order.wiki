# Создание контейнера 
docker build -t MyContainerName .
# Запуск контейнера 
docker run -it --rm -p 33333:33333 --name my-running-app MyContainerName
# Dockerfile
FROM ubuntu

ENV TZ=Europe/Moscow
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone

RUN apt-get update
RUN apt-get install qtbase5-dev qtchooser qt5-qmake qtbase5-dev-tools -y
RUN apt-get install build-essential -y

WORKDIR /root/
RUN mkdir server
WORKDIR /root/server/
COPY *.cpp /root/server/
COPY *.h /root/server/
COPY *.pro /root/server/

RUN qmake echoServer.pro
RUN make

ENTRYPOINT ["./echoServer"]