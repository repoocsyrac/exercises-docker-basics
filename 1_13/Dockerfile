FROM golang:1.16

WORKDIR /app
COPY . .

EXPOSE 8080

RUN go build -o /server .

ENTRYPOINT ["/server"]
