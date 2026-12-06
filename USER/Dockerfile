FROM almalinux:9
RUN dnf install nginx -y
# this will create roboshop user
RUN useradd roboshop
USER roboshop
CMD ["sleep", "20000"]

# by default it will run with ROOT USER it is not secure