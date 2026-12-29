FROM ubuntu

COPY . /

EXPOSE 5001

RUN apt-get update \
 && apt-get install -y curl \
 && curl -fsSL https://deb.nodesource.com/setup_16.x -o /nodesource_setup.sh \
 && bash /nodesource_setup.sh \
 && apt-get install -y nodejs \
 && npm install package.json \
 && npm run build \
 && npm install -g serve


ENTRYPOINT ["serve", "-s", "-l", "5001", "build"]

