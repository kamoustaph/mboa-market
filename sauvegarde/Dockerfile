FROM postgres:18-alpine

COPY --chmod=755 sauvegarder.sh /usr/local/bin/sauvegarder
COPY --chmod=600 crontab /etc/crontabs/root

HEALTHCHECK --interval=30s --timeout=5s --start-period=90s --retries=3 \
    CMD find /sauvegardes -name '*.sql.gz' -mmin -2 | grep -q . || exit 1

ENTRYPOINT ["crond", "-f", "-d", "8"]
