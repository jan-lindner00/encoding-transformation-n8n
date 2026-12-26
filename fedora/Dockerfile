FROM fedora:latest
RUN dnf install -y convmv openssh-server && dnf clean all \
 && ssh-keygen -A && useradd -m n8n && mkdir -p /files
COPY --chown=n8n:n8n n8n_key.pub /home/n8n/.ssh/authorized_keys
RUN chown n8n:n8n /home/n8n/.ssh /files \
 && chmod 700 /home/n8n/.ssh && chmod 600 /home/n8n/.ssh/authorized_keys
RUN echo 'export LANG=C.UTF-8' > /etc/profile.d/utf8.sh
CMD ["/usr/sbin/sshd", "-D", "-e"]