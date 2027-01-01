FROM ubuntu:24.04
RUN apt-get update -qq && apt-get install -y -qq --no-install-recommends clang lld git ca-certificates curl tar gzip libc6-dev >/dev/null
ARG BLOOD_VERSION=0.0.30
ARG BLOOD_SHA256_X86_64=634709a5df3dcea0b6922ad6d48c426cfe92987f1457c4a13e678ab4915cf1ab
ARG BLOOD_SHA256_ARM64=db755c912a1de54152ba1cb7bebcc0cf7266356416df4f29e650df3bae96a387
RUN case "$(dpkg --print-architecture)" in \
      amd64) arch=x86_64; sum=${BLOOD_SHA256_X86_64} ;; \
      arm64) arch=arm64; sum=${BLOOD_SHA256_ARM64} ;; \
      *) echo "no Blood archive for this architecture" >&2; exit 1 ;; \
    esac \
 && curl -fsSL -o /tmp/b.tgz https://github.com/anomalyco/blood/releases/download/v${BLOOD_VERSION}/blood-${BLOOD_VERSION}-linux-${arch}.tar.gz \
 && echo "${sum}  /tmp/b.tgz" | sha256sum -c - && mkdir -p /opt/blood && tar -xzf /tmp/b.tgz -C /opt/blood && rm /tmp/b.tgz
ENV PATH=/opt/blood:$PATH BLOOD_TOOLCHAIN=local BLOOD_TOOLCHAIN_AUTO=0
