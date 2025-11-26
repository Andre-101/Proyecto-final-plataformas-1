FROM debian:12-slim

RUN apt-get update && \
    apt-get install -y kea-dhcp4-server && \
    rm -rf /var/lib/apt/lists/*

RUN mkdir -p /leases /var/run/kea /run/kea

EXPOSE 67/udp

CMD ["kea-dhcp4", "-c", "/kea-dhcp4.json"]
