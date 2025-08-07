# 基础镜像
FROM nginx:latest
# 维护者
MAINTAINER ericlezhang@tencent.com
# 注释
label dockerfile-std
# 构建时环境变量
ARG port=80
# 运行时的环境变量
ENV port 80
# 拷贝
COPY test.txt /
# 拷贝并解压
ADD test.tar /
# 指定工作目录
WORKDIR /
# 构建时执行的命令
run ls
# 换一个工作目录
WORKDIR /test
run ls

# 容器启动时执行的命令
# cmd形式 docker run -it --rm test:v1 echo 222 结果是222，说明cmd命令会被覆盖
CMD ["-g","daemon off;"]
# cmd形式 docker run -it --rm test:v1 echo 333 结果是222，说明ENTRYPOINT命令不会被覆盖
ENTRYPOINT ["nginx"]
# 若CMD和ENTRYPOINT都存在
# CMD ["111"]
# ENTRYPOINT ["echo"]
# 则会有以下结果，执行后cmd会被当作ENTRYPOINT的参数去使用

# 暴露端口 1.开发人员方便查看 2.-P动态映射端口
EXPOSE ${port}
# 挂载卷
VOLUME /data
# 健康检查     每隔5s检查一次   超市时间3s
HEALTHCHECK --interval=5s --timeout=3s CMD curl -fs http://localhost/ || exit 1
# docker build -t test:v1 .
# docker run -it --rm test:v1