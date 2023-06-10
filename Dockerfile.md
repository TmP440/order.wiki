# создание контейнера 
docker build -t MyContainerName .
# запуск контейнера 
docker run -it --rm -p 33333:33333 --name my-running-app MyContainerName