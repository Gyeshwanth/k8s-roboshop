# why create ,becz app docker image lightweight that some cmd not avaible that why create docker image with required packages cmd
# Use AlmaLinux 9 as the base image
FROM almalinux:9
  
  # Install troubleshooting packages
RUN dnf install -y telnet net-tools iputils curl && \
dnf clean all
  
  # Create a non-root user
RUN useradd roboshop
  
  # Switch to roboshop user
USER roboshop
  
  # Keep the container running
CMD ["sleep", "100000"]
