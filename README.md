# Technologie chmurowe laboratorium 11
## Piotr Zalewski I1S6 TI 6.2

### Opis zadania:
Trzy kontenery z serwerem NGinx w wersji latest. Są one podłączone do sieci mostkowej lab11net. Zracają stronę z informacjami o numerze laboratorium i autorze. Korzystają z wolumenów do odczytania pliku html strony i zapisywania logów.

### Instrukcja uruchomienia:
1. Przygotować potrzebną strukturę katalogów:
```bash
mkdir -p ~/lab11/html
mkdir -p ~/lab11/logs/web1
mkdir -p ~/lab11/logs/web2
mkdir -p ~/lab11/logs/web3
```
2. Utworzyć plik html z zawartością strony:
```bash
echo "<html><body><h1>Laboratorium 11, Piotr Zalewski</h1></body></html>" > ~/lab11/html/index.html
```
3. Utworzyć sieć mostkową lab11net:
```bash
docker network create --driver bridge lab11net
```
4. Uruchomić kontenery web1, web2, web3:
```bash
docker run -d --name web1 \
  --network lab11net \
  -p 8081:80 \
  --mount type=bind,source=$HOME/lab11/html,target=/usr/share/nginx/html,readonly \
  --mount type=bind,source=$HOME/lab11/logs/web1,target=/var/log/nginx \
  nginx:latest

docker run -d --name web2 \
  --network lab11net \
  -p 8082:80 \
  --mount type=bind,source=$HOME/lab11/html,target=/usr/share/nginx/html,readonly \
  --mount type=bind,source=$HOME/lab11/logs/web2,target=/var/log/nginx \
  nginx:latest

docker run -d --name web3 \
  --network lab11net \
  -p 8083:80 \
  --mount type=bind,source=$HOME/lab11/html,target=/usr/share/nginx/html,readonly \
  --mount type=bind,source=$HOME/lab11/logs/web3,target=/var/log/nginx \
  nginx:latest
```
5. Potwierdzić dostęp do kontenerów w sieci lab11net z poziomu systemu macierzystego: 
```bash
curl http://localhost:8081
curl http://localhost:8082
curl http://localhost:8083
```
6. Potwierdzić dostęp do logów w dedykowanych katalogach z poziomu systemu macierzystego:
```bash
cat ~/lab11/logs/web1/access.log
cat ~/lab11/logs/web2/access.log
cat ~/lab11/logs/web3/access.log
```
7. Potwierdzić ustawienia wolumenów w kontenerach:
```bash
docker inspect web1 | jq '.[].Mounts'
docker inspect web2 | jq '.[].Mounts'
docker inspect web3 | jq '.[].Mounts'
```
8. Potwierdzić podłączenie kontenerów do sieci lab11net:
```bash
docker network inspect lab11net | jq '.[].Containers'
```
