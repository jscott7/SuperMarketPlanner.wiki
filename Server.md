# Description

# Start the Container
Use the following command line:
`docker run -d -p 8080:8080 --mount source=smktdata,target=/home/pi/data rest-server`

Data is stored on a Docker volume: [Details here](https://jscosblog.blogspot.com/2019/07/docker-volume-control.html)