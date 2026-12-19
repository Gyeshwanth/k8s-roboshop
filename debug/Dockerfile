# why create ,becz app docker image lightweight that some cmd not avaible that why create docker image with required packages cmd
# Use AlmaLinux 9 as the base image
FROM almalinux:9

RUN dnf install -y --allowerasing \
    telnet \
    net-tools \
    iputils \
    curl && \
    dnf clean all

RUN useradd roboshop

USER roboshop

CMD ["sleep", "100000"]
