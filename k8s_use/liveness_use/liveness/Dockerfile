FROM golang:1.22-alpine as builder
WORKDIR /go/src/kubeimooc.com/liveness
COPY . .

RUN go env -w GO111MODULE=on \
&& go env -w GOPROXY=https://goproxy.cn,direct \
&& go env -w CGO_ENABLED=0 \
&& go env \
&& go mod tidy \
&& go build -o server .

FROM alpine:latest

LABEL MAINTAINER="919432841@qq.com"
WORKDIR /go/src/kubeimooc.com/liveness
COPY --from=0 /go/src/kubeimooc.com/liveness/server ./

EXPOSE 8080
ENTRYPOINT ./server
