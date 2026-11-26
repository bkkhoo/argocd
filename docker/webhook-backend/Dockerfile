FROM registry.access.redhat.com/ubi10/ubi-minimal:10.2

LABEL product.description="Generic Webhook Backend" \
      product.display-name=GenericWebhookBackend \
      product.version=1.0

ENV HOME /opt/webhook-backend
WORKDIR $HOME

USER root
COPY --chown=8001:0 \
     requirements.txt \
     webhook-backend.py \
     ./

RUN microdnf -y --setopt=tsflags=nodocs --setopt=install_weak_deps=0 install python3.12 python3.12-pip procps \
 && microdnf -y clean all \
 && ln -sf /usr/bin/python3.12 /usr/bin/python3 \
 && python3.12 -m pip install --no-cache-dir --only-binary :all: -r requirements.txt \
 && python3.12 -m py_compile *.py \
 && chown -R 8001:root $HOME \
 && chmod -R g+rw $HOME

USER 8001
EXPOSE 8443/tcp
ENTRYPOINT ["python3.12", "./webhook-backend.py"]
