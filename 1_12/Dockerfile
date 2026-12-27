FROM ubuntu

EXPOSE 5001

WORKDIR /usr/src/app

RUN apt-get update

RUN apt-get install -y curl

RUN curl -sL https://deb.nodesource.com/setup_16.x | bash

RUN apt install -y nodejs

RUN npm install -g serve

COPY package* ./

RUN npm install

COPY . .

RUN npm run build

CMD ["serve", "-s", "-l", "5001", "build"]
