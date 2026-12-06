ARG version
FROM almalinux:${version:-9}
ARG course="docker" \
    trainer="siva" \
    duration="10HR"
ENV course=${course}
    trainer=${trainer}
RUN echo "course is: ${course}, trainer is: {trainer}, version is: ${version}"
RUN ["sleep", "300"]
# docker build --build-arg course=devops -t arg:v1 .
# with the above command overide command line, and it will work on only build time.
# docker build -t arg:v1 --progress=plain --no-cache --build-arg version=10 . 
